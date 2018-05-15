## Encode

```
jmh:run -jvmArgs "-XX:+UseG1GC -XX:MaxGCPauseMillis=256 -XX:MaxMetaspaceSize=2g -XX:MetaspaceSize=500m -Xms4g -Xmx4g -Xss2m" -rf json .*.encode.*
```

[Result](https://github.com/tkrs/json-bench/wiki/Encode)

## Decode

```
jmh:run -jvmArgs "-XX:+UseG1GC -XX:MaxGCPauseMillis=256 -XX:MaxMetaspaceSize=2g -XX:MetaspaceSize=500m -Xms4g -Xmx4g -Xss2m" -rf json .*.decode.*
```

[Result](https://github.com/tkrs/json-bench/wiki/Decode)

Note:
  - The reason why `-Xss` is added to the JVM option is that `StackOverflowError` will occurs in following benchmarks:
    - spray-json
    - argonaut
    - uPickle
    - json4s
