1) EIP is a static public ipv4 address. This doesn't support ipv6 versons
2) To use an elastic ip address, we first assign it to an AWS account and then assign it to an instance or an ENI 
   (Elastic Network Interface) eth0 of that instance
3) If our instance has a public address and then we assign a EIP to the instance, then the public ipv4 address 
   will be released to the AWS pool of addresses, also the public DNS name changes to match the new EIP
4) EIP will be charged if it is not associated with an ec2 instance
5) There is a limit of 5 EIP per AWS region
6) We can recover an EIP, which is released from our account
   > aws ec2 allocate-address --domain vpc --address 203.0.113.3

