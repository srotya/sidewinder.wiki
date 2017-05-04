Sidewinder is designed for speed so there are a few tradeoff design decisions to achieve high performance.

### Not Idempotent
This database is NOT idempotent, there's absolutely no way of guaranteeing that with Sidewinder, every write is considered unique even though it might have already been written. Therefore any replays of data will cause duplication. The fundamentals of the database rely on a fast and fair compression algorithm for time series data. This compression algorithm uses a flat byte array structure and has no tree like structure to identify unique data points. Additionally time series data in general is always incrementing and rarely if ever require historic edits, specially the ones coming from IoT or APM use cases therefore the need for transactional persistence or even idempotent writes is not needed. Sidewinder is thus an append only database with no concept of idempotency. Also without this design, performance will be severally impacted since tracking each unique datapoint is challenging specially when there are millions expected to be written every second.

The database does allow a very crude control to reject data points with timestamp older than the current one however this is only valid for a given time series bucket. With this setting disabled historic data can be streamed however if a data point was to be replayed it will be stored again.

### Memory than Disk
The performance of this DB comes from the fact that all critical path items are kept in memory even in disk mode. This includes DB metadata, DB-Measurement map, Measurement-Timeseries map, Tag index and Timeseries bucket map. This is to ensure that there never is the necessity to lookup from disk. Even for a disk storage engine all edits are made to in-memory datastructures before the deltas are persisted to disk. For timeseries writes, memory mapped files are used that relies on the operating system page caching to perform writes with no sync flush therefore there's a slight possibility that in case of a power failure the writes were never flushed to disk. However, clustering is under-development and replicas will solve this problem of consistency due to abrupt termination of machines.

### Adjacency List Index
Firstly indices are created per measurement to ensure that the tag index never grows to an unreasonable size. The bigger the tag index the slower it will be to look up or to index new items in it. Indices get hit every time a new datapoint is ingested so tags can be converted to the hashed row keys which is how they are stored in a sorted map. 

### 