## Benchmark Result

```
> jmh:run -jvmArgs "-XX:+UseG1GC -XX:MaxGCPauseMillis=256 -XX:MaxMetaspaceSize=2g -XX:MetaspaceSize=500m -Xms4g -Xmx4g -Xss2m" -rf json

[info] Benchmark                            (depth)  (length)   Mode  Cnt       Score      Error  Units
[info] DeepBench.encodeArgonaut                1000         1  thrpt   20    1534.036 ±   72.895  ops/s
[info] DeepBench.encodeCirceAuto               1000         1  thrpt   20    2277.426 ±   71.894  ops/s
[info] DeepBench.encodeCirceAutoJackson        1000         1  thrpt   20     157.018 ±    6.102  ops/s
[info] DeepBench.encodeCirceAutoJacksonB       1000         1  thrpt   20     178.907 ±    4.619  ops/s
[info] DeepBench.encodeCirceManual             1000         1  thrpt   20    3244.294 ±  359.062  ops/s
[info] DeepBench.encodeCirceManualJackson      1000         1  thrpt   20     160.282 ±   10.624  ops/s
[info] DeepBench.encodeCirceManualJacksonB     1000         1  thrpt   20     182.020 ±    8.216  ops/s
[info] DeepBench.encodeJackson                 1000         1  thrpt   20   11319.605 ±  200.195  ops/s
[info] DeepBench.encodeJacksonB                1000         1  thrpt   20   11751.656 ±  218.698  ops/s
[info] DeepBench.encodeJson4sJackson           1000         1  thrpt   20     912.681 ±   20.059  ops/s
[info] DeepBench.encodeJson4sNative            1000         1  thrpt   20    1154.327 ±   13.314  ops/s
[info] DeepBench.encodeSprayJson               1000         1  thrpt   20    3391.454 ±  193.561  ops/s
[info] DeepBench.encodeUPickle                 1000         1  thrpt   20    4103.312 ±   40.479  ops/s
[info] DeepBench.encodeUPickleAst              1000         1  thrpt   20    2059.274 ±   22.605  ops/s
[info] PermBench.encodeArgonaut                  10        10  thrpt   20   16816.978 ±  594.467  ops/s
[info] PermBench.encodeArgonaut                  10       100  thrpt   20    1757.338 ±   22.057  ops/s
[info] PermBench.encodeArgonaut                 100        10  thrpt   20    1642.721 ±   60.323  ops/s
[info] PermBench.encodeArgonaut                 100       100  thrpt   20     133.304 ±    1.915  ops/s
[info] PermBench.encodeCirceAuto                 10        10  thrpt   20   23768.177 ±  345.312  ops/s
[info] PermBench.encodeCirceAuto                 10       100  thrpt   20    2383.051 ±   29.523  ops/s
[info] PermBench.encodeCirceAuto                100        10  thrpt   20    2307.951 ±   36.895  ops/s
[info] PermBench.encodeCirceAuto                100       100  thrpt   20     206.477 ±    8.596  ops/s
[info] PermBench.encodeCirceAutoJackson          10        10  thrpt   20   16415.559 ±  263.223  ops/s
[info] PermBench.encodeCirceAutoJackson          10       100  thrpt   20    1650.770 ±   24.846  ops/s
[info] PermBench.encodeCirceAutoJackson         100        10  thrpt   20     933.758 ±   11.325  ops/s
[info] PermBench.encodeCirceAutoJackson         100       100  thrpt   20      60.453 ±    3.017  ops/s
[info] PermBench.encodeCirceAutoJacksonB         10        10  thrpt   20   15374.379 ±  335.042  ops/s
[info] PermBench.encodeCirceAutoJacksonB         10       100  thrpt   20    1592.801 ±   19.718  ops/s
[info] PermBench.encodeCirceAutoJacksonB        100        10  thrpt   20     912.332 ±   11.728  ops/s
[info] PermBench.encodeCirceAutoJacksonB        100       100  thrpt   20      81.497 ±    2.392  ops/s
[info] PermBench.encodeCirceManual               10        10  thrpt   20   36819.413 ± 1269.045  ops/s
[info] PermBench.encodeCirceManual               10       100  thrpt   20    3587.947 ±   64.387  ops/s
[info] PermBench.encodeCirceManual              100        10  thrpt   20    3631.619 ±   32.949  ops/s
[info] PermBench.encodeCirceManual              100       100  thrpt   20     308.511 ±    6.606  ops/s
[info] PermBench.encodeCirceManualJackson        10        10  thrpt   20   22364.665 ±  262.373  ops/s
[info] PermBench.encodeCirceManualJackson        10       100  thrpt   20    2296.322 ±   41.665  ops/s
[info] PermBench.encodeCirceManualJackson       100        10  thrpt   20    1169.822 ±    8.735  ops/s
[info] PermBench.encodeCirceManualJackson       100       100  thrpt   20      71.504 ±    5.430  ops/s
[info] PermBench.encodeCirceManualJacksonB       10        10  thrpt   20   21399.165 ±  370.066  ops/s
[info] PermBench.encodeCirceManualJacksonB       10       100  thrpt   20    2202.382 ±   22.583  ops/s
[info] PermBench.encodeCirceManualJacksonB      100        10  thrpt   20    1112.515 ±   12.158  ops/s
[info] PermBench.encodeCirceManualJacksonB      100       100  thrpt   20      96.984 ±    3.128  ops/s
[info] PermBench.encodeJackson                   10        10  thrpt   20  127860.216 ± 1376.929  ops/s
[info] PermBench.encodeJackson                   10       100  thrpt   20   13252.109 ±  134.087  ops/s
[info] PermBench.encodeJackson                  100        10  thrpt   20   13622.915 ±  116.713  ops/s
[info] PermBench.encodeJackson                  100       100  thrpt   20    1296.307 ±   85.023  ops/s
[info] PermBench.encodeJacksonB                  10        10  thrpt   20  133281.917 ± 1441.127  ops/s
[info] PermBench.encodeJacksonB                  10       100  thrpt   20   13337.341 ±  156.022  ops/s
[info] PermBench.encodeJacksonB                 100        10  thrpt   20   13329.139 ±  142.659  ops/s
[info] PermBench.encodeJacksonB                 100       100  thrpt   20    1404.784 ±   11.125  ops/s
[info] PermBench.encodeJson4sJackson             10        10  thrpt   20    9411.953 ±  809.470  ops/s
[info] PermBench.encodeJson4sJackson             10       100  thrpt   20     938.571 ±   68.912  ops/s
[info] PermBench.encodeJson4sJackson            100        10  thrpt   20     908.513 ±   12.367  ops/s
[info] PermBench.encodeJson4sJackson            100       100  thrpt   20      85.455 ±    2.842  ops/s
[info] PermBench.encodeJson4sNative              10        10  thrpt   20   12111.113 ±  212.405  ops/s
[info] PermBench.encodeJson4sNative              10       100  thrpt   20    1199.492 ±   57.410  ops/s
[info] PermBench.encodeJson4sNative             100        10  thrpt   20    1188.398 ±   35.661  ops/s
[info] PermBench.encodeJson4sNative             100       100  thrpt   20     116.211 ±    1.922  ops/s
[info] PermBench.encodeSprayJson                 10        10  thrpt   20   39074.616 ± 1471.024  ops/s
[info] PermBench.encodeSprayJson                 10       100  thrpt   20    4074.838 ±   72.985  ops/s
[info] PermBench.encodeSprayJson                100        10  thrpt   20    3865.513 ±  161.132  ops/s
[info] PermBench.encodeSprayJson                100       100  thrpt   20     286.882 ±   44.461  ops/s
[info] PermBench.encodeUPickle                   10        10  thrpt   20   44170.335 ± 2131.663  ops/s
[info] PermBench.encodeUPickle                   10       100  thrpt   20    3704.616 ±   47.373  ops/s
[info] PermBench.encodeUPickle                  100        10  thrpt   20    4158.278 ±  168.254  ops/s
[info] PermBench.encodeUPickle                  100       100  thrpt   20     407.544 ±   27.337  ops/s
[info] PermBench.encodeUPickleAst                10        10  thrpt   20   21470.161 ± 1045.209  ops/s
[info] PermBench.encodeUPickleAst                10       100  thrpt   20    2141.507 ±  204.142  ops/s
[info] PermBench.encodeUPickleAst               100        10  thrpt   20    2055.965 ±  169.530  ops/s
[info] PermBench.encodeUPickleAst               100       100  thrpt   20     197.788 ±    3.881  ops/s
```
[visualized](https://jmh.morethan.io/?gist=https://gist.githubusercontent.com/tkrs/e3b92ba22a3dd0585e4bcfd53cd8f5ae/raw/dfbf88c9829d4f5ee73c70ce74196af9bd4b5a3d/json-bench-jmh-result.json)

Note:
  - The reason why `-Xss` is added to the JVM option is that `StackOverflowError` will occurs in following benchmarks:
    - spray-json
    - argonaut
    - uPickle
    - json4s

