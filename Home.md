> At one point in my life I worked with [Clickhouse](https://clickhouse.com/) and I had many routine tasks related to various data manipulations and database structures. 
These tasks were related to recalculations, one time data transfers / scripting / pipelines, legacy, research, 
analytics etc. I started this package just for fun.

How to install:

```bash
$ pip install ripley
```

Examples use the following [docker-compose files](https://github.com/d-ganchar/ripley/wiki/Docker-compose-files)

How to init:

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

client = Client(host='localhost', port=9000, user='default', password='', database='default')
clickhouse = from_clickhouse(client)
```

- [Clickhouse examples](https://github.com/d-ganchar/ripley/wiki/Clickhouse) requires [clickhouse-driver](https://pypi.org/project/clickhouse-driver/) / `pip install clickhouse-driver`

### Environment Variables

| Name | Description |
| ------ | ------ |
| AWS_ACCESS_KEY_ID  | see [Integrating S3](https://clickhouse.com/docs/en/integrations/s3) and `ClickhouseS3SettingsModel` |
| AWS_SECRET_ACCESS_KEY | see [Integrating S3](https://clickhouse.com/docs/en/integrations/s3) and `ClickhouseS3SettingsModel`  |