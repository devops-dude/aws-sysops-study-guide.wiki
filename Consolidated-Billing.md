# AWS Organizations

* Allow you to consolidate multiple AWS accounts into an organization that you create and centrally manage.

* The paying account is independent and does not access the resources of other accounts.

* If you have reserved instances in one account they can be used in other accounts when linked.

# Best practices

* Always enable multi-factor authentication on the root account.

* Always use a strong and complex password on the root account.

* Paying account should be used for billing purposes only.  Do not deploy resources in the paying account.