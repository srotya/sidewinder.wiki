Sidewinder by default uses Direct Byte Buffer for data storage, heap is used for metadata and tag indexing only. This allows for much larger overall memory utilization without degrading to JVM long pointers. 

Heap is also utilized for serving query requests and this is the primary cause of garbage creation in Sidewinder.

8GB heap will provide a decent memory for tag indexing and is a good starting point. The total memory requirement depends on the number of series and data points you expect to store as well as the frequency of data. Sidewinder uses Gorilla compression which on average will provide 1.5x to 12x compression depending on frequency of data points as well as granularity of timestamp.



