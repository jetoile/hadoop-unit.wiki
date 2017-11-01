# Use Cli to operate Hadoop Unit

Hadoop-unit can be used with common tools such as:

* [hdfs command](https://github.com/jetoile/hadoop-unit/wiki/Use-Cli-to-operate-Hadoop-Unit#hdfs-command)
* [kafka-console command](https://github.com/jetoile/hadoop-unit/wiki/Use-Cli-to-operate-Hadoop-Unit#kafka-console-command)
* [hbase shell](https://github.com/jetoile/hadoop-unit/wiki/Use-Cli-to-operate-Hadoop-Unit#hbase-shell)
* [hive shell](https://github.com/jetoile/hadoop-unit/wiki/Use-Cli-to-operate-Hadoop-Unit#hive-shell)
* [hive beeline](https://github.com/jetoile/hadoop-unit/wiki/Use-Cli-to-operate-Hadoop-Unit#hive-beeline)
* [cassandra shell](https://github.com/jetoile/hadoop-unit/wiki/Use-Cli-to-operate-Hadoop-Unit#cassandra-shell)
* [alluxio shell](https://github.com/jetoile/hadoop-unit/wiki/Use-Cli-to-operate-Hadoop-Unit#alluxio-shell)

# HDFS command

* From directory `HADOOP_HOME/bin`, execute command: 
```bash
hdfs dfs -ls hdfs://localhost:20112/
```

# Kafka-console command

* Download and unzip kafka
* From directory `KAFKA_HOME/bin` (or `KAFKA_HOME/bin/windows` for windows), execute command: 
```bash
kafka-console-consumer --zookeeper localhost:22010 --topic topic
```

# HBase Shell

* Download and unzip HBase
* set variable `HBASE_HOME`
* edit file `HBASE_HOME/conf/hbase-site.xml`:
```xml
<configuration>
	<property>
		<name>hbase.zookeeper.quorum</name>
		<value>127.0.0.1:22010</value>
	</property>
	<property>
		<name>zookeeper.znode.parent</name>
		<value>/hbase-unsecure</value>
	</property>
</configuration>
```

* From directory `HBASE_HOME/bin`, execute command: 
```bash
hbase shell
```

# Hive Shell

* Download and unzip Hive
* edit file `HIVE_HOME/conf/hive-site.xml`:
```xml
<configuration>
	<property>
		<name>hive.metastore.uris</name>
		<value>thrift://127.0.0.1:20102</value>
	</property>
</configuration>
```
* From directory `HIVE_HOME/bin`, execute command: 
```bash
hive
```

# Hive beeline


# Cassandra Shell

* Download and unzip cassandra
* From directory `CASSANDRA_HOME/bin`, execute command: 
```bash
./cqlsh localhost 13433
```

# Alluxio Shell

* Download and unzip alluxio
* edit file `ALLUXIO_HOME/conf/alluxio-env.sh`:
```properties
ALLUXIO_MASTER_HOSTNAME=localhost
```
* edit file `ALLUXIO_HOME/conf/alluxio-site.properties`:
```properties
alluxio.master.port=14001
```
* From directory `ALLUXIO_HOME/bin`, execute command: 
```bash
./alluxio fs ls <path>
```
