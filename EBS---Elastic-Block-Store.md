# EBS Volume Types

## Important Exam things to know
  * GP2 - Max volume size 16,385GiB (16 Terrabytes)
  * Max IOPS of 10,000 total.  If you need more you need to upgrade to IOPS (io1).
  * VolumeQueueLength - Scroll Down.

## General Purpose (SSD) gp2
  * Most workloads
  * System boot volumes
  * Virtual desktops
  * Low-latency apps
  * Dev and test environments
  * Max IOPS at 10,000
## Provisioned IOPS (SSD) io1
  * Critical business apps that sustain more than 10,000 IOPS or 160MiB/s of throughput.
  * Large database workloads.
## Throughput Optimized (HDD) st1
  * Streaming workloads with consistent fast throughput but at a low price.
  * Big Data
  * Data warehouse
  * Log processing
  * Cannot be a boot volume
## Cold (HDD) sc1
  * Large data infrequently accessed.
  * When lowest storage cost is important.
  * Cannot be boot volume.

# Pre-Warming EBS Volumes
  * New Volumes do not need to be initialized (formerly known as _initializing_) any longer.
  * Volumes restored from snapshots need to be _initialized_.  You can do this by reading all blocks of data before using the new volume.

Review - http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-initialize.html

# EBS CloudWatch Metrics

| Metric               | Units         | Exam? |
| :--------------------|:--------------|:------|
| VolumeReadBytes      | Bytes         |       | 
| VolumeWriteBytes     | Bytes                 |       
* Info on I/O ops in a specified period of time.  
* Sum - total number of bytes transferred.  
* Average - size of each I/O op during a time period.

| Metric               | Units         |       |
|:---------------------|:--------------|:------|
| VolumeReadOps        | Count         |       | 
| VolumeWriteOps       | Count         |       | 
* Total number of I/O ops in a specified period of time.  
* Note - Divide this total by number of secs in that time period to get IOPS per second.

| Metric               | Units         |       |
|:---------------------|:--------------|:------|
| VolumeTotalReadTime  | Seconds       |       | 
| VolumeTotalWriteTime | Seconds       |       |
* Time spent by all completed operations.

| Metric               | Units         |       |
|:---------------------|:--------------|:------|
| VolumeIdleTime       | Seconds       |       |
* Period of time when no read or write ops were submitted. |

| Metric               | Units         | Important for Exam | 
|:---------------------|:--------------|:------|
| VolumeQueueLength    | Count         | YES   | 
* Number of read and write op requests waiting to be completed for a specific time.  
* If this number is increasing it is a sign of high IOPS and you know to increase them.

| Metric               | Units         |       |
|:---------------------|:--------------|:------|
| VolumeThroughputPercentage | Percentage |    | 
* IOPS Only - The percentage of I/O ops per second delivered out of the total provisioned for a volume. 
* Note - During a write, if there are other pending requests in a minute the metric will be 100%.  A volume's I/O performance may also become degreaded due to an action you have taken (a snapshot, running on a non-ebs optimized instance, accessing data for the first time).

| Metric               | Units         |       |
|:---------------------|:--------------|:------|
| VolumeConsumedReadWriteOps | Count         |     | 
* IOPS Only - The total amount of read and write operations (normalized to 256K capacity units) consumed in a specified period of time.
* I/O operations that are smaller than 256K each count as 1 consumed IOPS. I/O operations that are larger than 256K are counted in 256K capacity units. For example, a 1024K I/O would count as 4 consumed IOPS.




          
# Volume Statuses  
     NOTE - IMPORTANT EXAM KNOWLEDGE (Understand Warning VS Impaired)

| Volume Status     | I/O Enabled Status                        | I/O Performance Status (Prov. IOPS only)  |
| :-----------------|:------------------------------------------| :-----------------------------------------|
| ok                | Enabled (I/O Enabled or I/O Auto-Enabled) | Normal                                    |
| **warning**       | Enabled (I/O Enabled or I/O Auto-Enabled) | **Degraded or Severely Degraded**
| **impaired**      | Disabled (offline and pending recovery or waiting for user enable) | **Stalled or Not Available** |
| insufficient-data | Insufficient Data                                                  | Insufficient Data |