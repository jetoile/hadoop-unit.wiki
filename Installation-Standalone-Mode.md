#Download Hadoop Unit

* Download it on [search.maven.org](http://search.maven.org/remotecontent?filepath=fr/jetoile/hadoop/hadoop-unit-standalone/2.5/hadoop-unit-standalone-2.5.tar.gz)
* Unzip it
* Edit files:
  * ```conf/hadoop.properties``` to acivate the components you want
  * ```conf/hadoop-unit-default.properties``` to set your variables:
    * ```maven.local.repo```: set the location to your maven local repository (ex: ~/<user>/.m2/repository for linux user or C:/Users/<user>/.m2/repository
    * ```maven.central.repo```: if you have a maven repository manager, set your repository 
