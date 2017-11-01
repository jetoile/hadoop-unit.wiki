# Install Hadoop Unit Standalone

* Download it on [search.maven.org](http://search.maven.org/remotecontent?filepath=fr/jetoile/hadoop/hadoop-unit-standalone/2.5/hadoop-unit-standalone-2.5.tar.gz)
* Unzip it
* Edit files:
  * ```conf/hadoop.properties``` to activate the components you want
  * ```conf/hadoop-unit-default.properties``` to set your variables:
    * ```maven.local.repo```: set the location to your maven local repository (ex: ~/<user>/.m2/repository for linux user or C:/Users/<user>/.m2/repository
    * ```maven.central.repo```: if you have a maven repository manager, set your repository 

## For linux/macOS users, run:
```bash
./bin/hadoop-unit-standalone console
```

## For Windows users:
* [download](http://www.apache.org/dyn/closer.cgi/hadoop/common/hadoop-2.7.4/hadoop-2.7.4.tar.gz), unzip apache hadoop on your OS and set your environment variable ```HADOOP_HOME``` to where you unzip apache hadoop
* edit the configuration file ```conf/logback.xml``` and delete the line: ```<withJansi>true</withJansi>``` 
* in a cmd terminal, launch:
```bash
cd bin
hadoop-unit-standalone.bat console
```

