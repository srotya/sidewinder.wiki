# DRAFT

Replication is critical for fault tolerance and is a key feature of a distributed fault tolerant system.


Sidewinder will use a push based replication model where replicas are pushed new updates rather than them polling for it, this is due to the potential of having hundreds of thousands of unique timeseries causing a poll based model to require either massive number of unnecessary poll requests even though there's been no new data points added to a given timeseries or require substantial memory footprint to track what timeseries have changed.