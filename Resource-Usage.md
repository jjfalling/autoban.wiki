Memory and CPU usage
autoban can use a significant amount of memory on the host you run it on. The more traffic you have and the more data you configure autoban to look at, the more it will use (possibly hundreds or thousands of MB). 

aut

To diagnose the resources usage, you can use _time -l autoban.pl_ on OS X or _time -v autoban.pl_ on linux.

# ****Elasticsearch Load:****
Lastly, depending on your ES cluster and how much data you are analyzing, this can put a high load on your ES cluster (or maybe crash it...).