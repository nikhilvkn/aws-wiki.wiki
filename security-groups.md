**Understanding:**

1) They are fundamentals of network security in AWS
2) By default all inbound traffics are blocked and all outbound traffics are allowed
3) We can also configure other security groups to allow / deny access
4) We can attach multiple security group to an ec2 instance
5) They are locked down to a region / VPC combination
6) When we launch an ec2 instance in VPC, we can assign upto 5 security groups to it
7) Security groups act at the instance level, not the subnet level
8) we can specify allow rules, but not deny rules
9) When we create a security group, it has no inbound rules

**Working with Security Groups:**

1) We can change the security groups for an instance when the instance is in the running or stopped state
2) We can't delete a default security group for a VPC
3) Security groups are associated with network interfaces
4) Security groups are stateful — if you send a request from your instance, the response traffic for that
   request is allowed to flow in regardless of inbound security group rules
5) Instances associated with a security group can't talk to each other unless you add rules allowing the traffic