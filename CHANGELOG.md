# Unreleased

# 3.3.0

* Update to PeerTube on AWS by FOSSonCloud pattern 3.3.0 (PeerTube v9.0.1; base image now Debian 13, so the default SSH user is `admin` instead of `ubuntu`).
* The stack update replaces the EC2 instance. The data volume, database, Redis and S3 contents are kept.
* No new or changed template parameters or outputs; no module variable changes.
* See the pattern CHANGELOG for details: https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-peertube/blob/main/CHANGELOG.md

# 3.2.1

* Update to PeerTube on AWS by FOSSonCloud pattern 3.2.1.
* Security fix: the PeerTube root password no longer leaks into CloudWatch logs, and the system log group now retains logs for 90 days.
* Adds a wait for the Redis endpoint to resolve during instance startup.
* Existing deployments should review the pattern's CHANGELOG for remediation steps (credential rotation and log cleanup): https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-peertube/blob/main/CHANGELOG.md

# 3.2.0

* Update to PeerTube on AWS by FOSSonCloud pattern 3.2.0.

# 3.1.2

* Update to PeerTube on AWS by FOSSonCloud pattern 3.1.2 (fixes a 502-on-launch bug caused by the Redis endpoint resolving empty in the CloudFormation template).

# 3.1.1

* Update to PeerTube on AWS by FOSSonCloud pattern 3.1.1.

# 3.1.0

* Upgrade to 3.1.0 of pattern (PeerTube on AWS by FOSSonCloud, PeerTube v8.2.3)
* Security fix: v8.1.6 fixed a SQL injection vulnerability that was actively exploited in the wild; v8.2.2/v8.2.3 include further hardening

# 3.0.0

* Upgrade to 3.0.0 of pattern (PeerTube on AWS by FOSSonCloud, PeerTube v8.1.5)
* Aurora PostgreSQL upgraded 15.4 -> 15.13 (causes brief downtime on stack update)
* ElastiCache Redis upgraded 6.2 -> 7.0
* AMI parameter renamed to `AsgAmiIdv300` (defaulted by the published template)

# 2.1.0

* Upgrade to 2.1.0 of OE Pattern (PeerTube 7.0.1)

# 0.1.2

* use bool type for variables

# 0.1.1

* Fix for graviton asg instance type

# 0.1.0

* Initial module development
