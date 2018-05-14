## Benchmark Result

- stdout:

```
> jmh:run -jvmArgs "-XX:+UseG1GC -XX:MaxGCPauseMillis=256 -XX:MaxMetaspaceSize=2g -XX:MetaspaceSize=500m -Xms4g -Xmx4g -Xss2m" -rf json

[info] Benchmark                          (depth)  (length)   Mode  Cnt       Score      Error  Units
[info] ArgonautDeepBenchS.encode             1000         1  thrpt   20    1516.560 ±   26.096  ops/s
[info] ArgonautPermBenchS.encode               10        10  thrpt   20   16319.015 ±  831.739  ops/s
[info] ArgonautPermBenchS.encode               10       100  thrpt   20    1602.457 ±   62.573  ops/s
[info] ArgonautPermBenchS.encode              100        10  thrpt   20    1607.285 ±  118.999  ops/s
[info] ArgonautPermBenchS.encode              100       100  thrpt   20     129.731 ±   10.202  ops/s
[info] CirceAutoDeepBenchS.encode            1000         1  thrpt   20    2281.099 ±  105.126  ops/s
[info] CirceAutoPermBenchS.encode              10        10  thrpt   20   24014.508 ±  703.111  ops/s
[info] CirceAutoPermBenchS.encode              10       100  thrpt   20    2309.652 ±   74.904  ops/s
[info] CirceAutoPermBenchS.encode             100        10  thrpt   20    2386.601 ±   34.509  ops/s
[info] CirceAutoPermBenchS.encode             100       100  thrpt   20     203.598 ±    6.228  ops/s
[info] CirceDeepBenchS.encode                1000         1  thrpt   20    3436.146 ±   87.063  ops/s
[info] CirceJacksonAutoDeepBenchB.encode     1000         1  thrpt   20     170.193 ±   21.007  ops/s
[info] CirceJacksonAutoDeepBenchS.encode     1000         1  thrpt   20     156.544 ±    9.321  ops/s
[info] CirceJacksonAutoPermBenchB.encode       10        10  thrpt   20   15130.241 ±  179.854  ops/s
[info] CirceJacksonAutoPermBenchB.encode       10       100  thrpt   20    1596.253 ±   36.086  ops/s
[info] CirceJacksonAutoPermBenchB.encode      100        10  thrpt   20     910.999 ±    9.193  ops/s
[info] CirceJacksonAutoPermBenchB.encode      100       100  thrpt   20      79.506 ±    1.842  ops/s
[info] CirceJacksonAutoPermBenchS.encode       10        10  thrpt   20   16297.872 ±  309.125  ops/s
[info] CirceJacksonAutoPermBenchS.encode       10       100  thrpt   20    1590.401 ±   21.999  ops/s
[info] CirceJacksonAutoPermBenchS.encode      100        10  thrpt   20     927.223 ±   18.134  ops/s
[info] CirceJacksonAutoPermBenchS.encode      100       100  thrpt   20      58.256 ±    4.585  ops/s
[info] CirceJacksonDeepBenchB.encode         1000         1  thrpt   20     185.741 ±    4.995  ops/s
[info] CirceJacksonPermBenchB.encode           10        10  thrpt   20   19010.097 ±  986.322  ops/s
[info] CirceJacksonPermBenchB.encode           10       100  thrpt   20    2125.023 ±   82.879  ops/s
[info] CirceJacksonPermBenchB.encode          100        10  thrpt   20    1108.223 ±   24.373  ops/s
[info] CirceJacksonPermBenchB.encode          100       100  thrpt   20      97.080 ±    7.348  ops/s
[info] CircePermBenchS.encode                  10        10  thrpt   20   38541.569 ±  353.182  ops/s
[info] CircePermBenchS.encode                  10       100  thrpt   20    3776.342 ±   27.873  ops/s
[info] CircePermBenchS.encode                 100        10  thrpt   20    3688.978 ±   42.579  ops/s
[info] CircePermBenchS.encode                 100       100  thrpt   20     314.270 ±    3.566  ops/s
[info] JacksonScalaDeepBenchB.encode         1000         1  thrpt   20   12337.715 ±  260.755  ops/s
[info] JacksonScalaDeepBenchS.encode         1000         1  thrpt   20   11914.015 ±   96.573  ops/s
[info] JacksonScalaPermBenchB.encode           10        10  thrpt   20  132341.359 ±  955.017  ops/s
[info] JacksonScalaPermBenchB.encode           10       100  thrpt   20   13169.721 ±   76.120  ops/s
[info] JacksonScalaPermBenchB.encode          100        10  thrpt   20   13234.301 ±  203.898  ops/s
[info] JacksonScalaPermBenchB.encode          100       100  thrpt   20    1369.580 ±   32.900  ops/s
[info] JacksonScalaPermBenchS.encode           10        10  thrpt   20  127850.787 ± 1037.315  ops/s
[info] JacksonScalaPermBenchS.encode           10       100  thrpt   20   13317.230 ±  119.622  ops/s
[info] JacksonScalaPermBenchS.encode          100        10  thrpt   20   13523.119 ±   76.083  ops/s
[info] JacksonScalaPermBenchS.encode          100       100  thrpt   20    1309.431 ±   14.274  ops/s
[info] Json4sJacksonDeepBenchS.encode        1000         1  thrpt   20     968.500 ±   10.040  ops/s
[info] Json4sJacksonPermBenchS.encode          10        10  thrpt   20    9787.938 ±   62.423  ops/s
[info] Json4sJacksonPermBenchS.encode          10       100  thrpt   20     950.764 ±   28.207  ops/s
[info] Json4sJacksonPermBenchS.encode         100        10  thrpt   20     973.375 ±   51.840  ops/s
[info] Json4sJacksonPermBenchS.encode         100       100  thrpt   20      79.038 ±    2.285  ops/s
[info] Json4sNativeDeepBenchS.encode         1000         1  thrpt   20    1166.353 ±   13.016  ops/s
[info] Json4sNativePermBenchS.encode           10        10  thrpt   20   12275.518 ±  334.104  ops/s
[info] Json4sNativePermBenchS.encode           10       100  thrpt   20    1242.742 ±   16.551  ops/s
[info] Json4sNativePermBenchS.encode          100        10  thrpt   20    1202.916 ±   18.633  ops/s
[info] Json4sNativePermBenchS.encode          100       100  thrpt   20     115.451 ±    3.142  ops/s
[info] SprayJsonDeepBenchS.encode            1000         1  thrpt   20    3581.840 ±   32.517  ops/s
[info] SprayJsonPermBenchS.encode              10        10  thrpt   20   39535.366 ± 1335.161  ops/s
[info] SprayJsonPermBenchS.encode              10       100  thrpt   20    3920.551 ±  133.844  ops/s
[info] SprayJsonPermBenchS.encode             100        10  thrpt   20    4092.361 ±   44.823  ops/s
[info] SprayJsonPermBenchS.encode             100       100  thrpt   20     296.899 ±   39.922  ops/s
[info] UPickleASTDeepBenchS.encode           1000         1  thrpt   20    2014.494 ±  168.240  ops/s
[info] UPickleASTPermBenchS.encode             10        10  thrpt   20   23334.366 ±  779.853  ops/s
[info] UPickleASTPermBenchS.encode             10       100  thrpt   20    2244.900 ±  130.338  ops/s
[info] UPickleASTPermBenchS.encode            100        10  thrpt   20    2231.525 ±   95.343  ops/s
[info] UPickleASTPermBenchS.encode            100       100  thrpt   20     187.757 ±   10.943  ops/s
[info] UPickleDeepBenchS.encode              1000         1  thrpt   20    4035.575 ±  124.339  ops/s
[info] UPicklePermBenchS.encode                10        10  thrpt   20   45486.533 ±  546.477  ops/s
[info] UPicklePermBenchS.encode                10       100  thrpt   20    3949.890 ±  613.156  ops/s
[info] UPicklePermBenchS.encode               100        10  thrpt   20    4445.806 ±  107.495  ops/s
[info] UPicklePermBenchS.encode               100       100  thrpt   20     346.374 ±   44.332  ops/s
```
- json: https://gist.githubusercontent.com/tkrs/e3b92ba22a3dd0585e4bcfd53cd8f5ae/raw/05422d017e79b12a6add89158e1879a08af0151b/json-bench-jmh-result.json

Note:
  - The reason why `-Xss` is added to the JVM option is that `StackOverflowError` will occur in:
    - SprayJsonDeepBench.encode
    - ArgonautDeepBench.encode
    - UPickleDeepBench.encode
    - Json4sNativeDeepBench.encode

