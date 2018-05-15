```
[info] Benchmark                (depth)  (length)   Mode  Cnt      Score      Error  Units
[info] Case1.decodeArgonaut          10        10  thrpt   20  12491.817 ±  609.676  ops/s
[info] Case1.decodeCirceAuto         10        10  thrpt   20  22722.560 ±  236.969  ops/s
[info] Case1.decodeCirceManual       10        10  thrpt   20  28711.097 ± 1834.196  ops/s
[info] Case1.decodeJackson           10        10  thrpt   20  45696.976 ±  717.114  ops/s
[info] Case1.decodeSprayJson         10        10  thrpt   20  42912.084 ±  921.777  ops/s
[info] Case1.decodeUPickle           10        10  thrpt   20   9162.607 ±  443.964  ops/s
[info] Case2.decodeArgonaut         100        10  thrpt   20   1154.881 ±   52.081  ops/s
[info] Case2.decodeCirceAuto        100        10  thrpt   20   2382.217 ±   27.018  ops/s
[info] Case2.decodeCirceManual      100        10  thrpt   20   3084.366 ±   65.275  ops/s
[info] Case2.decodeJackson          100        10  thrpt   20   4593.269 ±   92.954  ops/s
[info] Case2.decodeSprayJson        100        10  thrpt   20   4065.962 ±  118.774  ops/s
[info] Case2.decodeUPickle          100        10  thrpt   20    113.475 ±   40.644  ops/s
[info] Case3.decodeArgonaut          10       100  thrpt   20   1089.389 ±   59.588  ops/s
[info] Case3.decodeCirceAuto         10       100  thrpt   20   2216.199 ±   80.773  ops/s
[info] Case3.decodeCirceManual       10       100  thrpt   20   2908.753 ±   66.632  ops/s
[info] Case3.decodeJackson           10       100  thrpt   20   4925.129 ±   71.603  ops/s
[info] Case3.decodeSprayJson         10       100  thrpt   20   4203.516 ±   56.922  ops/s
[info] Case3.decodeUPickle           10       100  thrpt   20    919.548 ±   23.499  ops/s
[info] Case4.decodeArgonaut         100       100  thrpt   20     91.447 ±    1.895  ops/s
[info] Case4.decodeCirceAuto        100       100  thrpt   20    223.889 ±    7.101  ops/s
[info] Case4.decodeCirceManual      100       100  thrpt   20    261.642 ±    5.911  ops/s
[info] Case4.decodeJackson          100       100  thrpt   20    488.381 ±    8.618  ops/s
[info] Case4.decodeSprayJson        100       100  thrpt   20    385.003 ±   28.986  ops/s
[info] Case4.decodeUPickle          100       100  thrpt   20      8.607 ±    0.679  ops/s
[info] Case5.decodeArgonaut        1000         1  thrpt   20   1101.744 ±   73.677  ops/s
[info] Case5.decodeCirceAuto       1000         1  thrpt   20   2330.606 ±   56.413  ops/s
[info] Case5.decodeCirceManual     1000         1  thrpt   20   2861.692 ±   90.784  ops/s
[info] Case5.decodeJackson         1000         1  thrpt   20   4581.090 ±   49.566  ops/s
[info] Case5.decodeSprayJson       1000         1  thrpt   20   3677.371 ±  385.609  ops/s
```

[visualized](https://jmh.morethan.io/?gist=https://gist.githubusercontent.com/tkrs/e3b92ba22a3dd0585e4bcfd53cd8f5ae/raw/f3b15751d6a1719c55b076f7517a1bc0a90844b8/json-bench-jmh-decode-result.json)