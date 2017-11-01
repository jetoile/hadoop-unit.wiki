# Focus on ElasticSearch

Under the hood, to run ElasticSearch, this is how it works:
* ElasticSearch is downloaded
* A Java Process is run to start ElasticSearch

To know from where ElasticSearch has to be downloaded, the variable ```elasticsearch.download.url``` from the configuration file ```hadoop-unit-default.properties``` is used.

To know which version of ElasticSearch has to be downloaded, the variable ```elasticsearch.version``` from the configuration file ```hadoop-unit-default.properties``` is used.