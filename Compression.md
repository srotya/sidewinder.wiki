Sidewinder's performance can be attributed to the compression algorithms used by it for storing numerical timeseries data. Compression not only helps reduce the amount of stored but also helps improve performance for read, writes and complex analytics.

Timeseries data can be highly compressible as documented by the [Facebook Gorilla paper](http://www.vldb.org/pvldb/vol8/p1816-teller.pdf) ranging anywhere from 3-50x data compression making storage of large number of timeseries on a single machine practical.

Sidewinder comes with several compression schemes with varied level of complexity and performance.

### Compression Schemes
| Compression Name | Write Performance | Read Performance | Compression Ratio | Limitations |
|------------------|-------------------|------------------|-------------------|-------------|
|       None       |||| Memory |
|  Delta of Delta  |   | || Memory |
|      Gorilla     |       17.8M/s     |       28.5M/s    |   450MB / 15.25GB = 33.8x |Consistency issues|
|  Byzantine-Mem   |       39.3M/s     |       210M/s     |   300MB / 15.25GB = 50x |  None   |
|  Byzantine-Disk  |       36.7M/s     |       210M/s     |   300MB / 15.25GB = 50x |  None   |

The above tests were performed by writing a single timeseries with 100M data points (ts & value) via these compression schemes. 

Notes:

* 100M data points = 100,000,000 * 16 bytes = 15.25GB

* Byzantine is now the default compression scheme in Sidewinder

* Above tests were performed on a late 2013 Macbook Pro

* These are single thread performance numbers