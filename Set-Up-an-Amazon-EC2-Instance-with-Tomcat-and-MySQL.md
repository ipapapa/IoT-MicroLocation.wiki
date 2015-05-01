### Tools
* An AWS Account
* Installed Tomcat
* Installed MySQL 
* Mac/PC

## AWS Setup
* Log into you account and from the list of Amazon Web Service select EC2.
* Time to create an instance to install: click the button Launch Instance.
* Select the Quick Launch Wizard option and the Amazon Linux AMI 2013.03.01 64 bit instance. Click "Continue"
* Pop up with a PEM file download will be created. Download and in a Explorer window, and rename the file from ".pem.txt" and remove the ".txt". Resume on page.
* Create a new key pair. Enter a name for your key pair (i.e. iotpurdue) and download your key pair (i.e. iotpurdue.pem).
* Select the quick start security group.
* Launch your instance. _ (Don't forget to terminate when not in use!)_

## SSH
* chmod your .pem file as follows:
` chmod 600 ~/iotpurdue.pem `
* Use that address (and a path to your .pem file) to ssh into your instance:
` ssh ec2-user@ec2-50-17-14-16.compute-1.amazonaws.com -i ~/iotpurdue.pem `

## Elastic IP (for permanent IP because the public DNS address changes when you restart your instance.) 
* Click Elastic IPs in the AWS Management Console (left navigation bar)
* Allocate a new IP address and associate it with your instance

##Tomcat
The default Tomcat server uses port 8080. You need to open that port on your instance to make sure your Tomcat server is available on the Web
* In the AWS Management Console, select Security Groups (left navigation bar)
* Select the quick-start group, the Inbound tab and add port 8080. (Click “Add Rule” and then “Apply Rule Changes”.)

## MySQL Workbench
* Choose Standard TCP/IP over SSH in the Setup New Connection dialog


