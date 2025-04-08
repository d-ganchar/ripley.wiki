> At one point in my life, I found myself working with [Clickhouse](https://clickhouse.com/), burdened by a stream of routine, one-off tasks related to data maintenance. These tasks were rooted in the project's distant past - tied to legacy pipelines and a generally poor architecture. The system had been built by specialists whose expertise lay more in finance and analytics than in designing technical solutions.
> 
> As a result, I had to write numerous throwaway scripts: scripts that generated temporary tables, computed ad hoc metrics, manipulated partitions, or simply reloaded data across various sources.
>
> I started this project as an experiment or maybe just for fun. Who knows, it might prove useful to someone. Honestly, it could easily be adapted for scheduled scripts or integrated into pipelines.
> 
> I have very little free time, and I work across a wide range of contexts so I try to write as many tests as I can - because `Ripley` is part of [Thedus](https://github.com/d-ganchar/thedus) package

How to install:

```bash
$ pip install ripley
$ pip install clickhouse-driver
```

See: 
- [Clickhouse Examples](https://github.com/d-ganchar/ripley/wiki/Clickhouse-Examples)
- [Clickhouse Resharding Example](https://github.com/d-ganchar/ripley/wiki/Clickhouse-resharding-example)
- [Airflow Example](https://github.com/d-ganchar/ripley/wiki/Airflow-example)