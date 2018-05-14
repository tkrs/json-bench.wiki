```
[info] Benchmark                (depth)  (length)   Mode  Cnt      Score      Error  Units
[info] Case1.decodeArgonaut          10        10  thrpt   20  11654.852 ±  223.922  ops/s
[info] Case1.decodeCirceManual       10        10  thrpt   20  30151.615 ±  685.837  ops/s
[info] Case1.decodeJackson           10        10  thrpt   20  47301.224 ± 1144.214  ops/s
[info] Case1.decodeUPickle           10        10  thrpt   20  25494.573 ±  936.689  ops/s
[info] Case2.decodeArgonaut         100        10  thrpt   20   1043.383 ±   38.537  ops/s
[info] Case2.decodeCirceManual      100        10  thrpt   20   3065.099 ±   58.896  ops/s
[info] Case2.decodeJackson          100        10  thrpt   20   4754.969 ±  164.569  ops/s
[info] Case2.decodeUPickle          100        10  thrpt   20   2664.111 ±   32.913  ops/s
[info] Case3.decodeArgonaut          10       100  thrpt   20   1195.457 ±   42.702  ops/s
[info] Case3.decodeCirceManual       10       100  thrpt   20   2896.885 ±   50.882  ops/s
[info] Case3.decodeJackson           10       100  thrpt   20   4987.262 ±   53.539  ops/s
[info] Case3.decodeUPickle           10       100  thrpt   20   2600.510 ±   87.830  ops/s
[info] Case4.decodeArgonaut         100       100  thrpt   20     95.846 ±    1.867  ops/s
[info] Case4.decodeCirceManual      100       100  thrpt   20    284.297 ±    5.287  ops/s
[info] Case4.decodeJackson          100       100  thrpt   20    490.276 ±    8.435  ops/s
[info] Case4.decodeUPickle          100       100  thrpt   20    277.564 ±    7.979  ops/s
[info] Case5.decodeArgonaut        1000         1  thrpt   20   1117.755 ±   22.049  ops/s
[info] Case5.decodeCirceManual     1000         1  thrpt   20   3122.056 ±  104.876  ops/s
[info] Case5.decodeJackson         1000         1  thrpt   20   4579.979 ±  213.300  ops/s
[info] Case5.decodeUPickle         1000         1  thrpt   20   2749.374 ±   73.186  ops/s
```

[visualized](https://jmh.morethan.io/?gist=https://gist.githubusercontent.com/tkrs/e3b92ba22a3dd0585e4bcfd53cd8f5ae/raw/3b7a45c53bb3297f790b6d0524d4fdf67df25ba1/json-bench-jmh-decode-result.json)