# Elastic Cache consists of two engines

* Memcached
* Redis

## CPU Utilization

### Memcached is multi-threaded.
It can handle CPU load up to 90%.  If it goes over 90% add more servers to the cluster.

### Redis is not multi-threaded. 
To determine when to scale take 90 and divide it by the number of cores.

Example:
> A cache.m1.xlarge.node has 4 cores.  90/4 = 22.5% would be the CPU threshold.

## Swap Usage

### Memcached
* Swap usage should be around 0 and stay under 50Mb.
* If it exceeds 50Mb you need to increase the memcached_connections_overhead_parameter.
* Memcached_connections_overhead defines the amount of memory to be reserved for memcached connections and other misc. overhead.

### Redis
No SwapUsage metric, instead use reserved-memory.

## Evictions
An eviction occurs when a new item is added to cache and an old item must be removed due to lack of free space.

### Memcached
* No threshold - Choose one based on your app.
* Either add more memory (scale up) to the nodes or add more nodes (scale out).

### Redis
* No threshold - Choose one based on your app.
* You can only add read replicas (Scale Out)

## Concurrent Connections
* No threshold - Choose one based on your app.
* If there is a large sustained spike in concurrent connections it can be either:
  * A large traffic spike OR
  * You application is not releasing connection like it should.
