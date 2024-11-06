Let's say we have large tables and we have prepared a cluster(2 shards + 2 replicas). We need to migrate data.

<details>
  <summary>docker-compose.yml</summary>

```yml
version: '3.5'
services:
  zookeeper:
    image: zookeeper:3.7
    container_name: zookeeper
    hostname: zookeeper
    networks:
      clickhouse-network:
        ipv4_address: 172.20.2.0
  clickhouse01:
    image: clickhouse/clickhouse-server:23.4.2.11-alpine
    container_name: nostromo0
    hostname: nostromo0
    networks:
      clickhouse-network:
        ipv4_address:  172.20.2.1
    ports:
      - "127.0.0.1:8123:8123"
      - "127.0.0.1:9000:9000"
    volumes:
      - ${PWD}/nostromo0:/etc/clickhouse-server
    depends_on:
      - zookeeper
  clickhouse02:
    image: clickhouse/clickhouse-server:23.4.2.11-alpine
    container_name: nostromo1
    hostname: nostromo1
    networks:
      clickhouse-network:
        ipv4_address:  172.20.2.2
    volumes:
      - ${PWD}/nostromo1:/etc/clickhouse-server
    depends_on:
      - zookeeper
  clickhouse03:
    image: clickhouse/clickhouse-server:23.4.2.11-alpine
    container_name: jones0
    hostname: jones0
    networks:
      clickhouse-network:
        ipv4_address:  172.20.2.3
    volumes:
      - ${PWD}/jones0:/etc/clickhouse-server
    depends_on:
      - zookeeper
  clickhouse04:
    image: clickhouse/clickhouse-server:23.4.2.11-alpine
    container_name: jones1
    hostname: jones1
    networks:
      clickhouse-network:
        ipv4_address:  172.20.2.4
    volumes:
      - ${PWD}/jones1:/etc/clickhouse-server
    depends_on:
      - zookeeper

networks:
  clickhouse-network:
    name: clickhouse-network
    ipam:
      config:
        - subnet: 172.20.0.0/16
</details>
<details>
  <summary>users.xml</summary>

```xml
<?xml version="1.0"?>
<company>
    <profiles>
        <default>
            <max_memory_usage>10000000000</max_memory_usage>
            <use_uncompressed_cache>0</use_uncompressed_cache>
            <load_balancing>in_order</load_balancing>
            <log_queries>1</log_queries>
        </default>
    </profiles>

    <users>
        <default>
            <password></password>
            <profile>default</profile>
            <networks>
                <ip>::/0</ip>
            </networks>
            <quota>default</quota>
        </default>
        <admin>
            <password>123</password>
            <profile>default</profile>
            <networks>
                <ip>::/0</ip>
            </networks>
            <quota>default</quota>
        </admin>
    </users>

    <quotas>
        <default>
            <interval>
                <duration>3600</duration>
                <queries>0</queries>
                <errors>0</errors>
                <result_rows>0</result_rows>
                <read_rows>0</read_rows>
                <execution_time>0</execution_time>
            </interval>
        </default>
    </quotas>
</company>
```
</details>