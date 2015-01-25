### Memory and CPU usage
autoban can use a significant amount of memory on the host you run it on. The more traffic you have and the more data you configure autoban to look at, the more it will use. I under load tests I see between 10-90MB/process. 

autoban can max out all of your cpus/cores. Some tasks fork, such as searching for data on ip addresses. The number of forks is configurable in autoban.conf and you will need to see what values work best for your use case. The more cores you can allocate to autoban, the faster it will be (up to a point). 


To diagnose the resources usage, you can use _time -l autoban.pl_ on OS X or _time -v autoban.pl_ on linux (full path to time is usually required).

### Elasticsearch Load
Lastly, depending on your ES cluster and how much data you are analyzing, this can put a high load on your ES cluster (or maybe crash it...).