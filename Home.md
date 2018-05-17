```
jmh:run -jvmArgs "-XX:+UseG1GC -XX:MaxGCPauseMillis=256 -XX:MaxMetaspaceSize=2g -XX:MetaspaceSize=500m -Xms4g -Xmx4g -Xss2m" -rf json
```

```
[info] Benchmark                       (depth)  (length)   Mode  Cnt       Score      Error  Units
[info] Case1.decodeArgonaut                 10        10  thrpt   20   12002.994 ±  115.677  ops/s
[info] Case1.decodeCirceAuto                10        10  thrpt   20   23284.588 ±  307.244  ops/s
[info] Case1.decodeCirceManual              10        10  thrpt   20   30049.324 ±  482.553  ops/s
[info] Case1.decodeJackson                  10        10  thrpt   20   47012.937 ± 1193.625  ops/s
[info] Case1.decodeSprayJson                10        10  thrpt   20   40609.241 ± 3067.485  ops/s
[info] Case1.decodeUPickle                  10        10  thrpt   20   24848.184 ±  267.213  ops/s
[info] Case1.decodeUPickleAst               10        10  thrpt   20   21286.393 ± 1939.747  ops/s
[info] Case1.encodeArgonaut                 10        10  thrpt   20   17140.751 ±  538.435  ops/s
[info] Case1.encodeCirceAuto                10        10  thrpt   20   24253.037 ±  264.387  ops/s
[info] Case1.encodeCirceAutoJackson         10        10  thrpt   20   16369.471 ±  316.104  ops/s
[info] Case1.encodeCirceManual              10        10  thrpt   20   36171.342 ±  520.463  ops/s
[info] Case1.encodeCirceManualJackson       10        10  thrpt   20   21287.233 ±  564.073  ops/s
[info] Case1.encodeJackson                  10        10  thrpt   20  125261.945 ± 1012.288  ops/s
[info] Case1.encodeJson4sJackson            10        10  thrpt   20    9411.356 ±  239.288  ops/s
[info] Case1.encodeJson4sNative             10        10  thrpt   20   11989.149 ±  104.898  ops/s
[info] Case1.encodeSprayJson                10        10  thrpt   20   37762.886 ± 1070.331  ops/s
[info] Case1.encodeUPickle                  10        10  thrpt   20   47021.583 ±  660.983  ops/s
[info] Case1.encodeUPickleAst               10        10  thrpt   20   26820.874 ± 1050.470  ops/s
[info] Case2.decodeArgonaut                100        10  thrpt   20    1132.904 ±   53.907  ops/s
[info] Case2.decodeCirceAuto               100        10  thrpt   20    2478.794 ±   44.212  ops/s
[info] Case2.decodeCirceManual             100        10  thrpt   20    3187.301 ±   26.513  ops/s
[info] Case2.decodeJackson                 100        10  thrpt   20    4775.163 ±   43.468  ops/s
[info] Case2.decodeSprayJson               100        10  thrpt   20    4316.709 ±   65.708  ops/s
[info] Case2.decodeUPickle                 100        10  thrpt   20    2751.866 ±   50.537  ops/s
[info] Case2.decodeUPickleAst              100        10  thrpt   20    2261.093 ±   54.747  ops/s
[info] Case2.encodeArgonaut                100        10  thrpt   20    1714.693 ±   14.995  ops/s
[info] Case2.encodeCirceAuto               100        10  thrpt   20    2603.513 ±   59.451  ops/s
[info] Case2.encodeCirceAutoJackson        100        10  thrpt   20    1003.300 ±   10.973  ops/s
[info] Case2.encodeCirceManual             100        10  thrpt   20    3630.599 ±   58.897  ops/s
[info] Case2.encodeCirceManualJackson      100        10  thrpt   20    1153.868 ±   25.196  ops/s
[info] Case2.encodeJackson                 100        10  thrpt   20   13367.180 ±  240.335  ops/s
[info] Case2.encodeJson4sJackson           100        10  thrpt   20     942.720 ±   27.055  ops/s
[info] Case2.encodeJson4sNative            100        10  thrpt   20    1219.891 ±   28.784  ops/s
[info] Case2.encodeSprayJson               100        10  thrpt   20    4145.884 ±   90.662  ops/s
[info] Case2.encodeUPickle                 100        10  thrpt   20    4604.299 ±  122.764  ops/s
[info] Case2.encodeUPickleAst              100        10  thrpt   20    2634.788 ±  282.972  ops/s
[info] Case3.decodeArgonaut                 10       100  thrpt   20    1201.896 ±   15.121  ops/s
[info] Case3.decodeCirceAuto                10       100  thrpt   20    2264.714 ±   82.883  ops/s
[info] Case3.decodeCirceManual              10       100  thrpt   20    3041.431 ±   71.840  ops/s
[info] Case3.decodeJackson                  10       100  thrpt   20    4940.782 ±  132.823  ops/s
[info] Case3.decodeSprayJson                10       100  thrpt   20    4385.310 ±   97.163  ops/s
[info] Case3.decodeUPickle                  10       100  thrpt   20    2584.518 ±   51.022  ops/s
[info] Case3.decodeUPickleAst               10       100  thrpt   20    1913.935 ±   22.370  ops/s
[info] Case3.encodeArgonaut                 10       100  thrpt   20    1832.304 ±   25.819  ops/s
[info] Case3.encodeCirceAuto                10       100  thrpt   20    2424.321 ±   63.464  ops/s
[info] Case3.encodeCirceAutoJackson         10       100  thrpt   20    1718.242 ±   74.585  ops/s
[info] Case3.encodeCirceManual              10       100  thrpt   20    3574.201 ±  104.609  ops/s
[info] Case3.encodeCirceManualJackson       10       100  thrpt   20    2298.670 ±   32.245  ops/s
[info] Case3.encodeJackson                  10       100  thrpt   20   13302.951 ±   85.715  ops/s
[info] Case3.encodeJson4sJackson            10       100  thrpt   20    1004.976 ±    9.642  ops/s
[info] Case3.encodeJson4sNative             10       100  thrpt   20    1220.387 ±    8.261  ops/s
[info] Case3.encodeSprayJson                10       100  thrpt   20    4283.155 ±   95.845  ops/s
[info] Case3.encodeUPickle                  10       100  thrpt   20    4834.425 ±  146.568  ops/s
[info] Case3.encodeUPickleAst               10       100  thrpt   20    2600.105 ±  329.080  ops/s
[info] Case4.decodeArgonaut                100       100  thrpt   20      96.440 ±    2.333  ops/s
[info] Case4.decodeCirceAuto               100       100  thrpt   20     235.841 ±    2.149  ops/s
[info] Case4.decodeCirceManual             100       100  thrpt   20     281.038 ±    7.898  ops/s
[info] Case4.decodeJackson                 100       100  thrpt   20     489.659 ±   11.662  ops/s
[info] Case4.decodeSprayJson               100       100  thrpt   20     436.636 ±    8.551  ops/s
[info] Case4.decodeUPickle                 100       100  thrpt   20     274.775 ±    4.449  ops/s
[info] Case4.decodeUPickleAst              100       100  thrpt   20     181.172 ±    2.251  ops/s
[info] Case4.encodeArgonaut                100       100  thrpt   20     140.882 ±    1.889  ops/s
[info] Case4.encodeCirceAuto               100       100  thrpt   20     228.703 ±   11.641  ops/s
[info] Case4.encodeCirceAutoJackson        100       100  thrpt   20      66.508 ±    2.786  ops/s
[info] Case4.encodeCirceManual             100       100  thrpt   20     316.874 ±    4.691  ops/s
[info] Case4.encodeCirceManualJackson      100       100  thrpt   20      69.977 ±    9.082  ops/s
[info] Case4.encodeJackson                 100       100  thrpt   20    1333.940 ±   16.307  ops/s
[info] Case4.encodeJson4sJackson           100       100  thrpt   20      82.957 ±    2.129  ops/s
[info] Case4.encodeJson4sNative            100       100  thrpt   20     120.124 ±    1.784  ops/s
[info] Case4.encodeSprayJson               100       100  thrpt   20     370.179 ±    7.360  ops/s
[info] Case4.encodeUPickle                 100       100  thrpt   20     464.391 ±    6.492  ops/s
[info] Case4.encodeUPickleAst              100       100  thrpt   20     221.461 ±    4.300  ops/s
[info] Case5.decodeArgonaut               1000         1  thrpt   20    1173.287 ±   33.963  ops/s
[info] Case5.decodeCirceAuto              1000         1  thrpt   20    2485.053 ±   29.197  ops/s
[info] Case5.decodeCirceManual            1000         1  thrpt   20    3181.141 ±   38.773  ops/s
[info] Case5.decodeJackson                1000         1  thrpt   20    4632.096 ±  107.967  ops/s
[info] Case5.decodeSprayJson              1000         1  thrpt   20    3833.888 ±   41.967  ops/s
[info] Case5.decodeUPickle                1000         1  thrpt   20    2632.533 ±   24.914  ops/s
[info] Case5.decodeUPickleAst             1000         1  thrpt   20    1812.610 ±   36.178  ops/s
[info] Case5.encodeArgonaut               1000         1  thrpt   20    1548.895 ±   32.623  ops/s
[info] Case5.encodeCirceAuto              1000         1  thrpt   20    2241.715 ±   76.081  ops/s
[info] Case5.encodeCirceAutoJackson       1000         1  thrpt   20     159.757 ±    7.874  ops/s
[info] Case5.encodeCirceManual            1000         1  thrpt   20    3226.283 ±   70.631  ops/s
[info] Case5.encodeCirceManualJackson     1000         1  thrpt   20     156.972 ±   16.664  ops/s
[info] Case5.encodeJackson                1000         1  thrpt   20   11654.641 ±  202.352  ops/s
[info] Case5.encodeJson4sJackson          1000         1  thrpt   20     910.737 ±   12.452  ops/s
[info] Case5.encodeJson4sNative           1000         1  thrpt   20    1158.348 ±   18.129  ops/s
[info] Case5.encodeSprayJson              1000         1  thrpt   20    3618.881 ±  109.535  ops/s
[info] Case5.encodeUPickle                1000         1  thrpt   20    4379.551 ±   57.098  ops/s
[info] Case5.encodeUPickleAst             1000         1  thrpt   20    2335.501 ±  273.045  ops/s
```



Note:
  - [Visualized](https://jmh.morethan.io/?gist=https://gist.githubusercontent.com/tkrs/e3b92ba22a3dd0585e4bcfd53cd8f5ae/raw/5b5c3723e402b4a10b365dd86800793fe29a91ed/json-bench-jmh-result.json)
  - The reason why `-Xss` is added to the JVM option is that `StackOverflowError` will occurs in following benchmarks:
    - spray-json
    - argonaut
    - uPickle
    - json4s
