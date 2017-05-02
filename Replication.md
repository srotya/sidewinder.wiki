# DRAFT

Replication is critical for fault tolerance and is a key feature of a distributed fault tolerant system.


Sidewinder will use a push based replication model where replicas are pushed new updates rather than them polling for it, this is due to the potential of having hundreds of thousands of unique timeseries causing a poll based model to require either massive number of unnecessary poll requests even though there's been no new data points added to a given timeseries or require substantial memory footprint to track what timeseries have changed.

Merkle trees are ruled out as a data structure to support this due to the overhead of maintaining and updating the hash recursively once again due to the number of unique timeseries. Most byzantine compressed timeseries are only 1-5MB in size therefore the overhead of calculating this compared to the size of data transferred doesn't justify their use.