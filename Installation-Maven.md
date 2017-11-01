# Maven usage

There are 3 modes to integrate Hadoop Unit in your maven build:
* simple dependency usage
* use the maven integration plugin in mode embedded
* use the maven integration plugin in mode remote

# Simple dependency Usage

With maven, add dependencies of components which are needed.

Sample:
```xml
<dependency>
    <groupId>fr.jetoile.hadoop</groupId>
    <artifactId>hadoop-unit-hdfs</artifactId>
    <version>2.5</version>
    <scope>test</scope>
</dependency>
```

In test do:
```java
@BeforeClass
public static void setup() {
    HadoopBootstrap.INSTANCE.startAll();
}

@AfterClass
public static void tearDown() {
    HadoopBootstrap.INSTANCE.stopAll();
}
```

It is also possible to indicate which components you need.

```java
@BeforeClass
public static void setup() throws NotFoundServiceException {
    HadoopBootstrap.INSTANCE
        .start(Component.ZOOKEEPER)
        .start(Component.HDFS)
        .start(Component.HIVEMETA)
        .start(Component.HIVESERVER2)
        .startAll();
}

@AfterClass
public static void tearDown() throws NotFoundServiceException {
    HadoopBootstrap.INSTANCE
        .stopAll();
}
```

> **Note that because Hadoop Unit use, in this mode, the mecanism of maven dependency transitivity, if you just need, for example Hbase, you just need to indicate the dependency on the artifact ```hadoop-unit-hbase```.**

> **Automaticaly, Hadoop Unit will start Zookeeper and Hdfs under the hood and it will start then in the right order.**