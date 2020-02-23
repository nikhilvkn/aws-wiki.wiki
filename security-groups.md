Security groups in AWS
```
. They are fundamentals of network security in aws
. By default all inbound traffics are blocked and all outbound traffics are allowed
. We can also configure other security groups to allow / deny access
. We can attach multiple security group to an ec2 instance
. They are locked down to a region / VPC combination
. When we launch an ec2 instance in VPC, we can assign upto 5 security groups to it
. Security groups act at the instance level, not the subnet level
. we can specify allow rules, but not deny rules
. When we create a security group, it has no inbound rules
. Security groups are stateful — if you send a request from your instance, the response traffic for that request is allowed to flow in regardless of inbound security group rules
```

Working with Security Groups
```
. We can change the security groups for an instance when the instance is in the running or stopped state
. We can't delete a default security group for a VPC
. Security groups are associated with network interfaces
. Instances associated with a security group can't talk to each other unless you add rules allowing the traffic
```