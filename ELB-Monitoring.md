# ELB (Elastic Load Balancer) Monitoring

The ELB will only report metrics if there is traffic.  It reports in 60 second intervals.  The ELB will only report when there are request flowing through it.

## Metrics

| Metric             | Unit | Description |
|:-------------------|:-----|:-------------|
| HealthyHostCount   | Avg  | |
| UnHealthyHostCount | Avg  | |
| RequestCount       | Sum  | |
| Latency            | Avg  | |
| HTTPCode_ELB_4xx   | Sum  | |
| HTTPCode_ELB_5xx   | Sum  | |
| BackEndConnectionErrors | Sum | |
| SurgeQueueLength | Max | Pending Requests |
| SpillOverCount | Sum | Rejected due to queue being full. |
