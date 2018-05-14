# Benchmark Result
## To String

```
sbt:json-bench> jmh:run -jvmArgs "-XX:+UseG1GC -XX:MaxGCPauseMillis=256 -XX:MaxMetaspaceSize=2g -XX:MetaspaceSize=500m -Xms4g -Xmx4g -Xss2" .*S.encode

[info] ArgonautDeepBenchS.encode             1000         1  thrpt   20    1478.501 ±  158.361  ops/s
[info] ArgonautPermBenchS.encode               10        10  thrpt   20   16970.320 ±  420.984  ops/s
[info] ArgonautPermBenchS.encode               10       100  thrpt   20    1677.280 ±   42.414  ops/s
[info] ArgonautPermBenchS.encode              100        10  thrpt   20    1552.519 ±  182.162  ops/s
[info] ArgonautPermBenchS.encode              100       100  thrpt   20     138.140 ±    2.847  ops/s
[info] CirceAutoDeepBenchS.encode            1000         1  thrpt   20    2285.521 ±   78.229  ops/s
[info] CirceAutoPermBenchS.encode              10        10  thrpt   20   23917.105 ±  602.844  ops/s
[info] CirceAutoPermBenchS.encode              10       100  thrpt   20    2373.130 ±   84.394  ops/s
[info] CirceAutoPermBenchS.encode             100        10  thrpt   20    2382.202 ±   58.977  ops/s
[info] CirceAutoPermBenchS.encode             100       100  thrpt   20     203.794 ±    2.234  ops/s
[info] CirceJacksonAutoDeepBenchS.encode     1000         1  thrpt   20     136.296 ±   26.115  ops/s
[info] CirceJacksonAutoPermBenchS.encode       10        10  thrpt   20   14740.692 ± 2816.318  ops/s
[info] CirceJacksonAutoPermBenchS.encode       10       100  thrpt   20     952.473 ±   14.899  ops/s
[info] CirceJacksonAutoPermBenchS.encode      100        10  thrpt   20    1633.847 ±   29.931  ops/s
[info] CirceJacksonAutoPermBenchS.encode      100       100  thrpt   20      56.257 ±    6.969  ops/s
[info] CirceDeepBenchS.encode                1000         1  thrpt   20    3550.797 ±   60.526  ops/s
[info] CircePermBenchS.encode                  10        10  thrpt   20   36623.846 ±  386.212  ops/s
[info] CircePermBenchS.encode                  10       100  thrpt   20    3594.288 ±  122.392  ops/s
[info] CircePermBenchS.encode                 100        10  thrpt   20    3611.571 ±  140.365  ops/s
[info] CircePermBenchS.encode                 100       100  thrpt   20     305.577 ±   15.005  ops/s
[info] JacksonScalaDeepBenchS.encode         1000         1  thrpt   20   10049.809 ± 1740.344  ops/s
[info] JacksonScalaPermBenchS.encode           10        10  thrpt   20  121552.458 ± 8974.326  ops/s
[info] JacksonScalaPermBenchS.encode           10       100  thrpt   20   12342.085 ±  995.033  ops/s
[info] JacksonScalaPermBenchS.encode          100        10  thrpt   20   12877.382 ±  867.961  ops/s
[info] JacksonScalaPermBenchS.encode          100       100  thrpt   20    1268.671 ±   87.892  ops/s
[info] Json4sJacksonDeepBenchS.encode        1000         1  thrpt   20     851.565 ±  117.764  ops/s
[info] Json4sJacksonPermBenchS.encode          10        10  thrpt   20    9342.162 ±  397.409  ops/s
[info] Json4sJacksonPermBenchS.encode          10       100  thrpt   20     814.597 ±   80.094  ops/s
[info] Json4sJacksonPermBenchS.encode         100        10  thrpt   20     903.906 ±   41.073  ops/s
[info] Json4sJacksonPermBenchS.encode         100       100  thrpt   20      83.237 ±    5.032  ops/s
[info] Json4SNativeDeepBenchS.encode         1000         1  thrpt   20    1115.780 ±  107.001  ops/s
[info] Json4SNativePermBenchS.encode           10        10  thrpt   20   11619.116 ± 1376.384  ops/s
[info] Json4SNativePermBenchS.encode           10       100  thrpt   20    1184.864 ±   22.586  ops/s
[info] Json4SNativePermBenchS.encode          100        10  thrpt   20    1225.791 ±   25.796  ops/s
[info] Json4SNativePermBenchS.encode          100       100  thrpt   20     119.218 ±    2.610  ops/s
[info] SprayJsonDeepBenchS.encode            1000         1  thrpt   20    3644.413 ±  115.603  ops/s
[info] SprayJsonPermBenchS.encode              10        10  thrpt   20   38416.261 ± 1890.767  ops/s
[info] SprayJsonPermBenchS.encode              10       100  thrpt   20    3940.142 ±  139.906  ops/s
[info] SprayJsonPermBenchS.encode             100        10  thrpt   20    4002.417 ±  117.562  ops/s
[info] SprayJsonPermBenchS.encode             100       100  thrpt   20     307.385 ±   43.198  ops/s
[info] UPickleASTDeepBenchS.encode           1000         1  thrpt   20    1593.333 ±  479.231  ops/s
[info] UPickleASTPermBenchS.encode             10        10  thrpt   20   23140.008 ±  616.959  ops/s
[info] UPickleASTPermBenchS.encode             10       100  thrpt   20    2027.031 ±  241.831  ops/s
[info] UPickleASTPermBenchS.encode            100        10  thrpt   20    2132.527 ±  179.361  ops/s
[info] UPickleASTPermBenchS.encode            100       100  thrpt   20     207.789 ±    6.639  ops/s
[info] UPickleDeepBenchS.encode              1000         1  thrpt   20    3867.719 ±  262.922  ops/s
[info] UPicklePermBenchS.encode                10        10  thrpt   20   42646.550 ± 1998.305  ops/s
[info] UPicklePermBenchS.encode                10       100  thrpt   20    4069.009 ±  351.198  ops/s
[info] UPicklePermBenchS.encode               100        10  thrpt   20    3823.651 ±  695.433  ops/s
[info] UPicklePermBenchS.encode               100       100  thrpt   20     407.581 ±   27.762  ops/s
```

## To Bytes

```
sbt:json-bench> jmh:run -jvmArgs "-XX:+UseG1GC -XX:MaxGCPauseMillis=256 -XX:MaxMetaspaceSize=2g -XX:MetaspaceSize=500m -Xms4g -Xmx4g -Xss2" .*B.encode

[info] Benchmark                          (depth)  (length)   Mode  Cnt       Score       Error  Units
[info] CirceJacksonAutoDeepBenchB.encode     1000         1  thrpt   20     150.041 ±    27.006  ops/s
[info] CirceJacksonAutoPermBenchB.encode       10        10  thrpt   20   15253.134 ±   329.050  ops/s
[info] CirceJacksonAutoPermBenchB.encode       10       100  thrpt   20     906.005 ±    22.926  ops/s
[info] CirceJacksonAutoPermBenchB.encode      100        10  thrpt   20    1599.223 ±    39.230  ops/s
[info] CirceJacksonAutoPermBenchB.encode      100       100  thrpt   20      78.290 ±     4.859  ops/s
[info] CirceJacksonDeepBenchB.encode         1000         1  thrpt   20     174.954 ±    20.475  ops/s
[info] CirceJacksonPermBenchB.encode           10        10  thrpt   20   19924.689 ±   388.392  ops/s
[info] CirceJacksonPermBenchB.encode           10       100  thrpt   20    1040.443 ±    32.511  ops/s
[info] CirceJacksonPermBenchB.encode          100        10  thrpt   20    1943.498 ±   321.084  ops/s
[info] CirceJacksonPermBenchB.encode          100       100  thrpt   20      86.262 ±     7.315  ops/s
[info] JacksonScalaDeepBenchB.encode         1000         1  thrpt   20   11346.780 ±   700.515  ops/s
[info] JacksonScalaPermBenchB.encode           10        10  thrpt   20  122979.758 ± 10437.099  ops/s
[info] JacksonScalaPermBenchB.encode           10       100  thrpt   20   12476.949 ±   991.465  ops/s
[info] JacksonScalaPermBenchB.encode          100        10  thrpt   20   12589.412 ±   925.377  ops/s
[info] JacksonScalaPermBenchB.encode          100       100  thrpt   20    1321.039 ±   104.013  ops/s
```

Note:
  - The reason why `-Xss` is added to the JVM option is that `StackOverflowError` will occur in:
    - SprayJsonDeepBench.encode
    - ArgonautDeepBench.encode
    - UPickleDeepBench.encode
    - Json4sNativeDeepBench.encode