### Repartition

```python
# docker-compose -f clickhouse_v1.yml up -d

# let's say we have a table without partitions
client.execute("""CREATE OR REPLACE TABLE default.events (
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

tables = clickhouse.get_table_protocol()
system = clickhouse.get_system_protocol()
old_table = system.get_table_by_name('events')

clickhouse.get_db_protocol().create_db('maintenance')

# create new table without data with partitions by day
new_table = tables.create_table_as(from_table=old_table, table='new_events', db='maintenance', partition_by=['day'])
# insert data to new table
tables.insert_from_table(old_table, new_table)

# check partitions
for partition in system.get_table_partitions(table='new_events', db='maintenance'):
    logging.info('table %s, partition %s', partition.table, partition.partition)

# replace tables
tables.rename_table(table=old_table, new_name='old_events', db='maintenance')
tables.rename_table(table=new_table, new_name='events')
```
Logs:

```log
2024-10-31 16:33:54,344 [INFO] ripley: CREATE DATABASE IF NOT EXISTS maintenance
SETTINGS {}
2024-10-31 16:33:54,351 [INFO] ripley: 
CREATE TABLE maintenance.new_events
engine = MergeTree
ORDER BY name
PARTITION BY day
AS default.events

SETTINGS {}
2024-10-31 16:33:54,374 [INFO] root: table new_events, partition 2024-01-01
2024-10-31 16:33:54,375 [INFO] root: table new_events, partition 2025-01-01
2024-10-31 16:33:54,375 [INFO] ripley: RENAME TABLE default.events TO maintenance.old_events
SETTINGS {}
2024-10-31 16:33:54,383 [INFO] ripley: RENAME TABLE maintenance.new_events TO default.events
SETTINGS {}
```

### Replace Partitions
```python
# docker-compose -f clickhouse_v1.yml up -d
client.execute("""CREATE OR REPLACE TABLE default.events (
  value String,
  day Date
)
ENGINE MergeTree() ORDER BY value PARTITION BY day AS (SELECT 'old_value', '2024-01-01')""")

client.execute("""CREATE OR REPLACE TABLE default.fixed_events (
  value String,
  day Date
)
ENGINE MergeTree() ORDER BY value PARTITION BY day AS (SELECT 'NEW_VALUE', '2024-01-01')""")

tables = clickhouse.get_table_protocol()
prod_table = clickhouse.get_system_protocol().get_table_by_name('events')
fixed_table = clickhouse.get_system_protocol().get_table_by_name('fixed_events')
for partition in clickhouse.get_system_protocol().get_table_partitions(fixed_table.name):
    clickhouse.get_partition_protocol().replace_partition(
        from_table=fixed_table,
        to_table=prod_table,
        partition=partition.partition,
    )

logging.info(client.execute('SELECT * FROM default.events'))
```

Logs:
```text
2024-10-31 17:08:54,085 [INFO] ripley: ALTER TABLE default.events REPLACE PARTITION '2024-01-01' FROM default.fixed_events
SETTINGS {}
2024-10-31 17:08:54,089 [INFO] root: [('NEW_VALUE', datetime.date(2024, 1, 1))]
```