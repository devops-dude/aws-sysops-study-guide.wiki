# RDS Metrics

| Metric              | Units         | Exam? | Description                                  |
| :------------------ |:--------------|:------|:---------------------------------------------|
| BinLogDiskUsage     | Bytes         |       | Binary log size on master.  Applies to read-replicas.   
| CPUUtilization      | Percent       |       | Percentage of CPU Utilization.
| DatabaseConnections | Count         | Yes   | Number of DB connections in use.
| DiskQueueDepth      | Count         | Yes   | Outstanding IOs waiting to access disk. You want this to stay at Zero.  It is a sign you need to upgrade or maybe use read replicas.
| FreeableMemory      | Bytes         |       | Available RAM. 
| FreeStorageSpace    | Bytes         | Yes   | Available Storage Space.
| ReplicaLag (Seconds)| Seconds       | Yes   | ReadRep lag - MySQL PgSQL and MariaDB.
| SwapUsage           | Bytes         |       | Amount of Swap space used on DB instance.       
| ReadIOPS            | Count/Second  | Yes   | Average disk I/O operations per second.
| WriteIOPS           | Count/Second  | Yes   | Average disk I/O operations per second.
| ReadLatency         | Seconds       | Yes   | Average amount of time taken per disk I/O operation.
| WriteLatency        | Seconds       | Yes   | Average amount of time taken per disk I/O operation.
| ReadThroughput            | Bytes/Second |     | Average number of bytes read from disk per second.
| WriteThroughput           | Bytes/Second |     | Average number of bytes written to from disk per second.
| NetworkReceiveThroughput  | Bytes/Second |     | The incoming (Receive) network traffic on the DB instance.
| NetworkTransmitThroughput | Bytes/Second |     | The outgoing (Transmit) network traffic on the DB instance.

# RDS Cloudwatch Events