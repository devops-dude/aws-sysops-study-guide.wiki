# EBS Volume Types

## Exam things to know
  * GP2 - Max volume size 16,385GiB
  * Max IOPS of 10,000 total.  After this you need to upgrade to io1.

## General Purpose (SSD) gp2
  * Most workloads
  * System boot volumes
  * Virtual desktops
  * Low-latency apps
  * Dev and test environments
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

# Monitoring EBS

# Modifying EBS