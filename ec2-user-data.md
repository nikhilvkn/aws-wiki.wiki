AWS provides an option to run automated scripts while instance is booting up. This feature is called userdata.
We can pass shell scripts or cloud-init directives to userdata field.
```
Cloud-init is the service which is running in an instance
Cloud-config are the set of scripts that are executed as soon as the instance is started
```
1) We can pass a shell script like this,
```
#!/bin/bash
yum update -y
amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2
yum install -y httpd mariadb-server
systemctl start httpd
systemctl enable httpd
usermod -a -G apache ec2-user
chown -R ec2-user:apache /var/www
chmod 2775 /var/www
find /var/www -type d -exec chmod 2775 {} \;
find /var/www -type f -exec chmod 0664 {} \;
echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php
```
2) The script will be run by default as root user, so there is no need to add sudo
3) By default, user data scripts and cloud-init directives run only during the boot cycle when you first launch 
   an instance. 
```
How to run userdata each time instance is restarted?
- We can achieve this by configuring user data script and cloud directives with a mime-muti-part file

Content-Type: multipart/mixed; boundary="//"
MIME-Version: 1.0
--//
Content-Type: text/cloud-config; charset="us-ascii"
MIME-Version: 1.0
Content-Transfer-Encoding: 7bit
Content-Disposition: attachment; filename="cloud-config.txt"
#cloud-config
cloud_final_modules:
- [scripts-user, always]
--//
Content-Type: text/x-shellscript; charset="us-ascii"
MIME-Version: 1.0
Content-Transfer-Encoding: 7bit
Content-Disposition: attachment; filename="userdata.txt"
#!/bin/bash
/bin/echo "Hello World" >> /tmp/testfile.txt
--//

By default, cloud-init allows only one content type in user data at a time. However, 
this example shows both text/cloud-config and text/x-shellscript content-types in a mime-multi part file.

The text/cloud-config content type overrides how frequently user data is executed in the 
cloud-init package by setting the SCRIPTS-USER parameter to ALWAYS.

The text/x-shellscript content type provides the actual user script to be executed by the cloud-init cloud_final_modules module. In this case, there is only one line to be executed, which is 
'/bin/echo "Hello World." >> /tmp/testfile.txt'. 
Replace this line with the shell script that you want to execute during the instance boot.
```
4) Log file : `/var/log/cloud-init-output.log`
5) The user data script is located at `/var/lib/cloud/instances/instance-id/`
6) This script will not get removed after bringing instance up. We need to be careful while building a new AMI 
   from this instance
7) Example of cloud-init directives
```#cloud-config
repo_update: true
repo_upgrade: all

packages:
 - httpd
 - mariadb-server

runcmd:
 - [ sh, -c, "amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2" ]
 - systemctl start httpd
 - sudo systemctl enable httpd
 - [ sh, -c, "usermod -a -G apache ec2-user" ]
 - [ sh, -c, "chown -R ec2-user:apache /var/www" ]
 - chmod 2775 /var/www
 - [ find, /var/www, -type, d, -exec, chmod, 2775, {}, \; ]
 - [ find, /var/www, -type, f, -exec, chmod, 0664, {}, \; ]
 - [ sh, -c, 'echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php' ]
```
8) We can add our custom cloud-init directives at `/etc/cloud/cloud.cfg.d.`
9) A cloud-init can perform these tasks
```
Set the default locale.
Set the hostname.
Parse and handle user data.
Generate host private SSH keys.
Add a user's public SSH keys to .ssh/authorized_keys for easy login and administration.
Prepare the repositories for package management.
Handle package actions defined in user data.
Execute user scripts found in user data.
Mount instance store volumes, if applicable.
```