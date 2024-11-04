### Docker compose

<details>
  <summary>docker-compose.yml for examples. 2 services: Clickhouse + Minio(alternative to AWS S3)</summary>

```yml
version: '3.8'

services:
  clickhouse:
    image: clickhouse/clickhouse-server:23.4.2.11-alpine
    container_name: ripley_clickhouse
    network_mode: host
    logging:
      driver: none
    healthcheck:
      test: wget --no-verbose --tries=1 --spider localhost:8123/ping || exit 1
      interval: 2s
      timeout: 2s
      retries: 16

  s3:
    image: quay.io/minio/minio:RELEASE.2024-10-13T13-34-11Z
    network_mode: host
    logging:
      driver: none
    command:
      - server
      - --address=localhost:9001
      - /data
    environment:
      - MINIO_ROOT_USER=ripley_key
      - MINIO_ROOT_PASSWORD=ripley_secret
  ```
</details>

### Ripley init

<details>
  <summary>how to init clickhouse</summary>

```python
import logging
from logging.config import dictConfig
from clickhouse_driver import Client
from ripley import from_clickhouse

# enable logging
dictConfig({
    'version': 1,
    'formatters': {'standard': {'format': '%(asctime)s [%(levelname)s] %(name)s: %(message)s'}},
    'handlers': {
        'default': {
            'level': 'INFO',
            'formatter': 'standard',
            'class': 'logging.StreamHandler',
            'stream': 'ext://sys.stdout',
        },
    },
    'loggers': {
        '': {'handlers': ['default'], 'level': 'INFO'},
        'ripley': {'propagate': True},
    }
})

clickhouse = from_clickhouse(Client(host='localhost', port=9000, user='default', password='', database='default'))
```
</details>

### Repartitioning

```python
# let's say we have a table with incorrect partitioning
clickhouse.exec("""CREATE OR REPLACE TABLE default.events (
      value UInt64,
      name String,
      day Date
)
ENGINE MergeTree() ORDER BY name AS (
    SELECT rowNumberInAllBlocks()                           AS value,
           if(modulo(value, 3), 'name1', 'name2')           AS name,
           if(modulo(value, 3), '2024-01-01', '2025-01-01') AS day
      FROM generateRandom('a Array(Int8), d Decimal32(4), c Tuple(DateTime64(3), UUID)', 1, 1, 1)
 LIMIT 1000)""")

old_table = clickhouse.get_table_by_name('events')
clickhouse.create_db('maintenance')

# create a new table without data with partitions by day
new_table = clickhouse.create_table_as(from_table=old_table, table='new_events', db='maintenance', partition_by=['day'])
# insert data to new table
clickhouse.insert_from_table(old_table, new_table)

# check partitions
for partition in clickhouse.get_table_partitions(table='new_events', db='maintenance'):
    logging.info('table %s, partition %s', partition.table, partition.partition)

# replace tables
clickhouse.rename_table(table=old_table, new_name='old_events', db='maintenance')
clickhouse.rename_table(table=new_table, new_name='events')
```

<details>
  <summary>Logs</summary>

```log
2024-11-02 13:32:10,189 [INFO] ripley: CREATE DATABASE IF NOT EXISTS maintenance
SETTINGS {}
2024-11-02 13:32:10,194 [INFO] ripley: 
CREATE TABLE maintenance.new_events
engine = MergeTree
ORDER BY name
PARTITION BY day
AS default.events

SETTINGS {}
2024-11-02 13:32:10,204 [INFO] ripley: INSERT INTO maintenance.new_events SELECT * FROM default.events
SETTINGS {}
2024-11-02 13:32:10,213 [INFO] root: table new_events, partition 2024-01-01
2024-11-02 13:32:10,213 [INFO] root: table new_events, partition 2025-01-01
2024-11-02 13:32:10,213 [INFO] ripley: RENAME TABLE default.events TO maintenance.old_events
SETTINGS {}
2024-11-02 13:32:10,219 [INFO] ripley: RENAME TABLE maintenance.new_events TO default.events
SETTINGS {}
```
</details>

### Replace Partitions
```python
clickhouse.exec("""CREATE OR REPLACE TABLE default.events (
  value String,
  day Date
)
ENGINE MergeTree() ORDER BY value PARTITION BY day AS (SELECT 'old_value', '2024-01-01')""")

clickhouse.exec("""CREATE OR REPLACE TABLE default.fixed_events (
  value String,
  day Date
)
ENGINE MergeTree() ORDER BY value PARTITION BY day AS (SELECT 'NEW_VALUE', '2024-01-01')""")

prod_table = clickhouse.get_table_by_name('events')
fixed_table = clickhouse.get_table_by_name('fixed_events')
for partition in clickhouse.get_table_partitions(fixed_table.name):
    clickhouse.replace_partition(
        from_table=fixed_table,
        to_table=prod_table,
        partition=partition.partition,
    )

logging.info(clickhouse.exec('SELECT * FROM default.events'))
```

<details>
  <summary>Logs</summary>

```text
2024-11-02 13:34:35,903 [INFO] ripley: ALTER TABLE default.events REPLACE PARTITION '2024-01-01' FROM default.fixed_events
SETTINGS {}
2024-11-02 13:34:35,906 [INFO] root: [('NEW_VALUE', datetime.date(2024, 1, 1))]
```
</details>

### S3 sync

Example requires `boto3`:

```bash
$ pip install boto3==1.35.43
``` 

Environment Variables:

- `AWS_ACCESS_KEY_ID` - see [s3(path, [aws_access_key_id, aws_secret_access_key,]](https://clickhouse.com/docs/en/integrations/s3)
- `AWS_SECRET_ACCESS_KEY` - see [s3(path, [aws_access_key_id, aws_secret_access_key,]](https://clickhouse.com/docs/en/integrations/s3)

```python
import os
import boto3
from ripley.clickhouse_models.s3_settings import ClickhouseS3SettingsModel

os.environ['AWS_ACCESS_KEY_ID'] = 'ripley_key'
os.environ['AWS_SECRET_ACCESS_KEY'] = 'ripley_secret'


def prepare_structure():
    clickhouse.exec('DROP TABLE IF EXISTS data_from_s3')
    clickhouse.exec('DROP DATABASE IF EXISTS maintenanace')
    clickhouse.exec("""CREATE OR REPLACE TABLE default.calculated_data (value String, day Date)
    ENGINE MergeTree() ORDER BY day AS (SELECT 'field_value', '2024-01-01')""")

    aws = boto3.client('s3', endpoint_url='https://localhost:9001', region_name='us-east-1',
                       use_ssl=False, verify=False)

    for bucket in aws.list_buckets().get('Buckets', []):
        bucket_name = bucket['Name']
        files = aws.list_objects_v2(Bucket=bucket_name).get('Contents', [])
        files = [{'Key': f['Key']} for f in files]

        if files:
            aws.delete_objects(Bucket=bucket_name, Delete={'Objects': files})

        aws.delete_bucket(Bucket=bucket_name)
    aws.create_bucket(Bucket='ripley')


prepare_structure()
maintenance_db = 'maintenance'
clickhouse.create_db(maintenance_db)
table = clickhouse.get_table_by_name('events')

settings = ClickhouseS3SettingsModel(url='http://localhost:9001/ripley/ripley_s3_test4')
from_table = clickhouse.get_table_by_name('calculated_data')

# insert to s3
clickhouse.insert_table_to_s3(table=from_table, s3_settings=settings)
# create an empty table
new_table = clickhouse.create_table_as(from_table=from_table, table='data_from_s3', db=maintenance_db)
# insert from s3
clickhouse.insert_from_s3(new_table, s3_settings=settings)

new_table = clickhouse.get_table_by_name(new_table.name, new_table.database)
logging.info('%s.%s records: %s', new_table.database, new_table.name, new_table.total_rows)
```

<details>
  <summary>Logs</summary>

```text
2024-11-02 14:10:27,901 [INFO] botocore.credentials: Found credentials in environment variables.
2024-11-02 14:10:28,028 [INFO] ripley: CREATE DATABASE IF NOT EXISTS maintenance
SETTINGS {}
2024-11-02 14:10:28,045 [INFO] ripley: INSERT INTO FUNCTION s3('http://localhost:9001/ripley/ripley_s3_test4', '*', '*', 'CSV', 'auto') SELECT * FROM default.calculated_data
SETTINGS {}
2024-11-02 14:10:28,055 [INFO] ripley: 
CREATE TABLE maintenance.data_from_s3
engine = MergeTree
ORDER BY day
AS default.calculated_data

SETTINGS {}
2024-11-02 14:10:28,065 [INFO] ripley: INSERT INTO maintenance.data_from_s3 SELECT * FROM s3('http://localhost:9001/ripley/ripley_s3_test4', '*', '*', 'CSV', 'auto')
SETTINGS {}
2024-11-02 14:10:28,076 [INFO] root: maintenance.data_from_s3 records: 1
```
</details>

See: [ClickhouseS3SettingsModel](https://github.com/d-ganchar/ripley/blob/main/ripley/clickhouse_models/s3_settings.py)

### Insert from remote

In some cases we have small tables and we just need to copy them or add data from a remote server:

```python
from ripley.clickhouse_models.remote_settings import ClickhouseRemoteSettingsModel as RemoteSettings

# init structure
structure = {
    'legacy_example': ['fixed_products', 'fixed_tickets'],
    'legacy_example2': ['reports', 'issues'],
}

for remote_db, tables in structure.items():
    clickhouse.exec(f'DROP DATABASE IF EXISTS {remote_db}')
    clickhouse.exec(f'CREATE DATABASE {remote_db}')

    for table in tables:
        clickhouse.exec(f'DROP TABLE IF EXISTS copy_{table}')
        clickhouse.exec(f"""CREATE OR REPLACE TABLE {remote_db}.{table} (
              value String,
              day Date
            )
            ENGINE MergeTree() ORDER BY day AS (SELECT '{remote_db} - {table}', '2024-01-01')
        """)

# copy tables
settings = RemoteSettings('localhost:9000', user='default', password='')
for from_db, table_names in structure.items():
    settings.db = from_db
    for table_name in table_names:
        settings.table = table_name
        # skip create_table if you need only insert
        clickhouse.insert_from_remote(settings, table=f'copy_{table_name}', create_table=True)
```

<details>
  <summary>Logs</summary>

```text
2024-11-04 15:29:38,163 [INFO] ripley: create table "default.copy_fixed_products" from remote table "legacy_example.fixed_products", host: localhost:9000
2024-11-04 15:29:38,176 [INFO] ripley: CREATE TABLE default.copy_fixed_products (`value` String, `day` Date) ENGINE = MergeTree ORDER BY day SETTINGS index_granularity = 8192
2024-11-04 15:29:38,181 [INFO] ripley: INSERT INTO default.copy_fixed_products SELECT * FROM remote('localhost:9000', legacy_example, fixed_products, '*', '*')
SETTINGS {}
2024-11-04 15:29:38,185 [INFO] ripley: create table "default.copy_fixed_tickets" from remote table "legacy_example.fixed_tickets", host: localhost:9000
2024-11-04 15:29:38,189 [INFO] ripley: CREATE TABLE default.copy_fixed_tickets (`value` String, `day` Date) ENGINE = MergeTree ORDER BY day SETTINGS index_granularity = 8192
2024-11-04 15:29:38,193 [INFO] ripley: INSERT INTO default.copy_fixed_tickets SELECT * FROM remote('localhost:9000', legacy_example, fixed_tickets, '*', '*')
SETTINGS {}
2024-11-04 15:29:38,196 [INFO] ripley: create table "default.copy_reports" from remote table "legacy_example2.reports", host: localhost:9000
2024-11-04 15:29:38,199 [INFO] ripley: CREATE TABLE default.copy_reports (`value` String, `day` Date) ENGINE = MergeTree ORDER BY day SETTINGS index_granularity = 8192
2024-11-04 15:29:38,206 [INFO] ripley: INSERT INTO default.copy_reports SELECT * FROM remote('localhost:9000', legacy_example2, reports, '*', '*')
SETTINGS {}
2024-11-04 15:29:38,218 [INFO] ripley: create table "default.copy_issues" from remote table "legacy_example2.issues", host: localhost:9000
2024-11-04 15:29:38,232 [INFO] ripley: CREATE TABLE default.copy_issues (`value` String, `day` Date) ENGINE = MergeTree ORDER BY day SETTINGS index_granularity = 8192
2024-11-04 15:29:38,240 [INFO] ripley: INSERT INTO default.copy_issues SELECT * FROM remote('localhost:9000', legacy_example2, issues, '*', '*')
SETTINGS {}
```

</details>

You can use the next `Environment variables` for remote settings:

- `RIPLEY_REMOTE_CLICKHOUSE_ADDRESS`
- `RIPLEY_REMOTE_CLICKHOUSE_DB`
- `RIPLEY_REMOTE_CLICKHOUSE_TABLE`
- `RIPLEY_REMOTE_CLICKHOUSE_USER`
- `RIPLEY_REMOTE_CLICKHOUSE_PASSWORD`

### How to use [settings](https://clickhouse.com/docs/en/operations/settings/settings)

```python
clickhouse.set_settings({'max_memory_usage': 1})
print(clickhouse.settings)  # {'max_memory_usage': 1}
clickhouse.skip_settings()
print(clickhouse.settings)  # {}
```