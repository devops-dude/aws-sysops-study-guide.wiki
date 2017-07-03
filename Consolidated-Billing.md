# AWS Organizations

* Allow you to consolidate multiple AWS accounts into an organization that you create and centrally manage.

* The paying account is independent and does not access the resources of other accounts.

* If you have reserved instances in one account they can be used in other accounts when linked.

# Best practices

* Always enable multi-factor authentication on the root account.

* Always use a strong and complex password on the root account.

* Paying account should be used for billing purposes only.  Do not deploy resources in the paying account.

* You can setup billing alerts in the paying account to all linked accounts.

* You can still setup billing alerts on the linked accounts as well.

* You are limited to 20 linked accounts but, can request more.

## Cloud Trail

* Per AWS account and enabled per region.

* You can consolidate logs in an S3 bucket 

  * Turn on CloudTrail in the paying account.
  * Create a policy that allows cross account bucket access.
  * Turn on CloudTrail in the other accounts and use logs in the S3 bucket paying account.

# Exam Tips

* Consolidated billing allows you to get volume discounts on all of your accounts.

* Unused Reserve instances are applied against all EC2 instances in your group.

* CloudTrail is on a per region and per account basis but, can be aggregated to a single bucket in a paying account.