# Host Level Metrics:
* CPU
* Network
* Disk
* Status Check

* Memory checks are non-standard custom checks and not host level metrics.


# Log Retention

* By Default - 2 weeks
* You can retrieve data older than 2 weeks using the GetMetricStatistics API or third party tools offered by AWS partners.
* You can rerieve data from any terminated EC2 or ELB instance for up to 2 weeks after it has been terminated.


# Status Checks

## System Status Checks 
These checks monitor the _**physical**_ AWS systems required for an instance and ensure they are functioning properly.  You can not simulate an event with these checks.

Exam - To resolve system issues stop and start the VM.  It will relaunch on a new physical host.

## Instance Status Checks 
These checks monitor _**VM**_ software and network configuration for an instance.  You could trigger an event with these checks.

Exam - Troubleshoot by rebooting the instance or make modifications in your operating system.


# Exam Tips:

* RAM Utilization is a custom metric.
* By default EC2 Monitoring is 5 minutes.  Enabling detailed monitoring changes monitoring to 1 minute intervals.
* For customer metrics the lowest granularity setting is 1 minute.


# Practice - Install Ram and Disk metrics in Ubuntu (custom metrics)

http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/mon-scripts.html
http://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_PutMetricData.html

     sudo apt-get update
     sudo apt-get install -y unzip
     sudo apt-get install -y libwww-perl libdatetime-perl

     curl http://aws-cloudwatch.s3.amazonaws.com/downloads/CloudWatchMonitoringScripts-1.2.1.zip -O
     unzip CloudWatchMonitoringScripts-1.2.1.zip
     rm CloudWatchMonitoringScripts-1.2.1.zip
     cd aws-scripts-mon

## IAM Role:

    * cloudwatch:PutMetricData 
    * cloudwatch:GetMetricStatistics 
    * cloudwatch:ListMetrics 
    * ec2:DescribeTags 

* To perform a simple test run without posting data to CloudWatch   
 
    `./mon-put-instance-data.pl --mem-util --verify --verbose`

* To collect all available memory metrics and send them to CloudWatch   
 
    `./mon-put-instance-data.pl --mem-util --mem-used-incl-cache-buff --mem-used --mem-avail`

* To set a cron schedule for metrics reported to CloudWatch
   
      crontab -e      
      */5 * * * * ~/aws-scripts-mon/mon-put-instance-data.pl --mem-used-incl-cache-buff --mem-util --disk-space-util --disk-path=/ --from-cron

* To collect aggregated metrics for an Auto Scaling group and send them to Amazon CloudWatch without reporting individual instance metrics   
`./mon-put-instance-data.pl --mem-util --mem-used --mem-avail --auto-scaling=only`

* To collect aggregated metrics for instance type, AMI ID and region, and send them to Amazon CloudWatch without reporting individual instance metrics   
`./mon-put-instance-data.pl --mem-util --mem-used --mem-avail --aggregated=only`