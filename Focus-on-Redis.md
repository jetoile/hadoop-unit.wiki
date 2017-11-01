# Focus on Redis

Under the hood, to run Redis, this is how it works:
* Redis is downloaded
* An ant task is run to execute the ```make``` command

This is why Redis is not available on Windows.

To know where Redis has to be downloaded, the variable ```redis.download.url``` from the configuration file ```hadoop-unit-default.properties``` is used.

To know which version of Redis has to be downloaded, the variable ```redis.version``` from the configuration file ```hadoop-unit-default.properties``` is used.
