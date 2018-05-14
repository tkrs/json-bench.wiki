## Benchmark Result

```
> jmh:run -jvmArgs "-XX:+UseG1GC -XX:MaxGCPauseMillis=256 -XX:MaxMetaspaceSize=2g -XX:MetaspaceSize=500m -Xms4g -Xmx4g -Xss2m" -rf json

[info] Case1.encodeArgonaut                  10        10  thrpt   20   14024.543 ± 2547.511  ops/s
[info] Case1.encodeCirceAuto                 10        10  thrpt   20   23293.033 ±  568.344  ops/s
[info] Case1.encodeCirceAutoJackson          10        10  thrpt   20   15912.498 ±  564.482  ops/s
[info] Case1.encodeCirceAutoJacksonB         10        10  thrpt   20   15359.247 ±  326.361  ops/s
[info] Case1.encodeCirceManual               10        10  thrpt   20   35168.894 ± 1379.837  ops/s
[info] Case1.encodeCirceManualJackson        10        10  thrpt   20   20706.990 ±  472.472  ops/s
[info] Case1.encodeCirceManualJacksonB       10        10  thrpt   20   19294.887 ±  364.058  ops/s
[info] Case1.encodeJackson                   10        10  thrpt   20  123502.706 ± 1728.701  ops/s
[info] Case1.encodeJacksonB                  10        10  thrpt   20  127466.109 ± 2687.470  ops/s
[info] Case1.encodeJson4sJackson             10        10  thrpt   20    9399.748 ±  229.191  ops/s
[info] Case1.encodeJson4sNative              10        10  thrpt   20   12254.176 ±  171.646  ops/s
[info] Case1.encodeSprayJson                 10        10  thrpt   20   40032.485 ± 1953.919  ops/s
[info] Case1.encodeUPickle                   10        10  thrpt   20   42851.931 ± 1677.814  ops/s
[info] Case1.encodeUPickleAst                10        10  thrpt   20   23004.015 ±  624.718  ops/s
[info] Case2.encodeArgonaut                 100        10  thrpt   20    1647.920 ±   51.540  ops/s
[info] Case2.encodeCirceAuto                100        10  thrpt   20    2273.714 ±   73.218  ops/s
[info] Case2.encodeCirceAutoJackson         100        10  thrpt   20     927.463 ±   26.445  ops/s
[info] Case2.encodeCirceAutoJacksonB        100        10  thrpt   20     919.483 ±   11.598  ops/s
[info] Case2.encodeCirceManual              100        10  thrpt   20    3459.540 ±   59.628  ops/s
[info] Case2.encodeCirceManualJackson       100        10  thrpt   20    1109.605 ±   20.952  ops/s
[info] Case2.encodeCirceManualJacksonB      100        10  thrpt   20    1053.046 ±   13.616  ops/s
[info] Case2.encodeJackson                  100        10  thrpt   20   13087.883 ±   99.617  ops/s
[info] Case2.encodeJacksonB                 100        10  thrpt   20   12822.957 ±  327.682  ops/s
[info] Case2.encodeJson4sJackson            100        10  thrpt   20     877.584 ±   19.069  ops/s
[info] Case2.encodeJson4sNative             100        10  thrpt   20    1170.934 ±   38.095  ops/s
[info] Case2.encodeSprayJson                100        10  thrpt   20    3986.776 ±   66.683  ops/s
[info] Case2.encodeUPickle                  100        10  thrpt   20    3954.914 ±  407.993  ops/s
[info] Case2.encodeUPickleAst               100        10  thrpt   20    2230.106 ±   63.231  ops/s
[info] Case3.encodeArgonaut                  10       100  thrpt   20    1720.550 ±   64.453  ops/s
[info] Case3.encodeCirceAuto                 10       100  thrpt   20    2361.546 ±   38.361  ops/s
[info] Case3.encodeCirceAutoJackson          10       100  thrpt   20    1606.090 ±   41.144  ops/s
[info] Case3.encodeCirceAutoJacksonB         10       100  thrpt   20    1578.740 ±   35.895  ops/s
[info] Case3.encodeCirceManual               10       100  thrpt   20    3478.955 ±  101.558  ops/s
[info] Case3.encodeCirceManualJackson        10       100  thrpt   20    2167.525 ±   49.591  ops/s
[info] Case3.encodeCirceManualJacksonB       10       100  thrpt   20    2025.227 ±  162.533  ops/s
[info] Case3.encodeJackson                   10       100  thrpt   20   12735.578 ±  384.630  ops/s
[info] Case3.encodeJacksonB                  10       100  thrpt   20   12876.959 ±  209.228  ops/s
[info] Case3.encodeJson4sJackson             10       100  thrpt   20     898.922 ±   21.601  ops/s
[info] Case3.encodeJson4sNative              10       100  thrpt   20    1206.615 ±   26.155  ops/s
[info] Case3.encodeSprayJson                 10       100  thrpt   20    3950.814 ±  123.676  ops/s
[info] Case3.encodeUPickle                   10       100  thrpt   20    3923.000 ±  669.558  ops/s
[info] Case3.encodeUPickleAst                10       100  thrpt   20    2146.731 ±  202.720  ops/s
[info] Case4.encodeArgonaut                 100       100  thrpt   20     141.225 ±    3.274  ops/s
[info] Case4.encodeCirceAuto                100       100  thrpt   20     209.910 ±   11.153  ops/s
[info] Case4.encodeCirceAutoJackson         100       100  thrpt   20      57.847 ±    5.435  ops/s
[info] Case4.encodeCirceAutoJacksonB        100       100  thrpt   20      81.465 ±    2.118  ops/s
[info] Case4.encodeCirceManual              100       100  thrpt   20     288.278 ±    6.508  ops/s
[info] Case4.encodeCirceManualJackson       100       100  thrpt   20      66.160 ±    3.518  ops/s
[info] Case4.encodeCirceManualJacksonB      100       100  thrpt   20      92.978 ±    3.419  ops/s
[info] Case4.encodeJackson                  100       100  thrpt   20    1287.121 ±   34.103  ops/s
[info] Case4.encodeJacksonB                 100       100  thrpt   20    1347.616 ±   21.027  ops/s
[info] Case4.encodeJson4sJackson            100       100  thrpt   20      88.865 ±    3.409  ops/s
[info] Case4.encodeJson4sNative             100       100  thrpt   20     115.135 ±    1.549  ops/s
[info] Case4.encodeSprayJson                100       100  thrpt   20     353.224 ±    8.876  ops/s
[info] Case4.encodeUPickle                  100       100  thrpt   20     400.953 ±    4.259  ops/s
[info] Case4.encodeUPickleAst               100       100  thrpt   20     208.704 ±    7.369  ops/s
[info] Case5.encodeArgonaut                1000         1  thrpt   20    1525.205 ±   21.716  ops/s
[info] Case5.encodeCirceAuto               1000         1  thrpt   20    2244.021 ±   39.530  ops/s
[info] Case5.encodeCirceAutoJackson        1000         1  thrpt   20     160.791 ±    6.400  ops/s
[info] Case5.encodeCirceAutoJacksonB       1000         1  thrpt   20     181.390 ±    6.017  ops/s
[info] Case5.encodeCirceManual             1000         1  thrpt   20    3234.276 ±   43.725  ops/s
[info] Case5.encodeCirceManualJackson      1000         1  thrpt   20     157.976 ±   13.558  ops/s
[info] Case5.encodeCirceManualJacksonB     1000         1  thrpt   20     180.166 ±   14.222  ops/s
[info] Case5.encodeJackson                 1000         1  thrpt   20   11338.603 ±  433.894  ops/s
[info] Case5.encodeJacksonB                1000         1  thrpt   20   11798.331 ±  212.116  ops/s
[info] Case5.encodeJson4sJackson           1000         1  thrpt   20     905.329 ±   16.968  ops/s
[info] Case5.encodeJson4sNative            1000         1  thrpt   20    1166.469 ±   17.147  ops/s
[info] Case5.encodeSprayJson               1000         1  thrpt   20    3512.025 ±  220.328  ops/s
[info] Case5.encodeUPickle                 1000         1  thrpt   20    4013.793 ±   99.412  ops/s
[info] Case5.encodeUPickleAst              1000         1  thrpt   20    2136.387 ±   46.074  ops/s
```
[visualized](https://jmh.morethan.io/?gist=https://gist.githubusercontent.com/tkrs/e3b92ba22a3dd0585e4bcfd53cd8f5ae/raw/ffc53f7d7ccfadbf20fa256386f6c0098a49622f/json-bench-jmh-result.json)

Note:
  - The reason why `-Xss` is added to the JVM option is that `StackOverflowError` will occurs in following benchmarks:
    - spray-json
    - argonaut
    - uPickle
    - json4s

