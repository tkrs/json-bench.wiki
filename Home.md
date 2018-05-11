# Benchmark Result

```
> jmh:run -jvmArgsAppend "-Xss5m -Xms4g -Xmx4g"

[info] Benchmark              (depth)  (length)   Mode  Cnt      Score      Error  Units
[info] ArgonautBench.encode        10        10  thrpt   20  18764.106 ±  381.609  ops/s
[info] ArgonautBench.encode        10       100  thrpt   20   1756.753 ±  128.374  ops/s
[info] ArgonautBench.encode       100        10  thrpt   20   1891.845 ±   47.633  ops/s
[info] ArgonautBench.encode       100       100  thrpt   20    141.295 ±    5.111  ops/s
[info] CirceAutoBench.encode       10        10  thrpt   20  27212.287 ±  868.830  ops/s
[info] CirceAutoBench.encode       10       100  thrpt   20   2592.875 ±   54.894  ops/s
[info] CirceAutoBench.encode      100        10  thrpt   20   2575.043 ±   84.646  ops/s
[info] CirceAutoBench.encode      100       100  thrpt   20    229.817 ±   14.434  ops/s
[info] CirceBench.encode           10        10  thrpt   20  38149.643 ± 1266.305  ops/s
[info] CirceBench.encode           10       100  thrpt   20   3689.618 ±   93.385  ops/s
[info] CirceBench.encode          100        10  thrpt   20   3492.551 ±  112.945  ops/s
[info] CirceBench.encode          100       100  thrpt   20    331.776 ±    4.789  ops/s
[info] SprayJsonBench.encode       10        10  thrpt   20  41413.049 ±  932.726  ops/s
[info] SprayJsonBench.encode       10       100  thrpt   20   3829.054 ±  118.337  ops/s
[info] SprayJsonBench.encode      100        10  thrpt   20   4228.690 ±   78.765  ops/s
[info] SprayJsonBench.encode      100       100  thrpt   20    301.716 ±   53.013  ops/s
```