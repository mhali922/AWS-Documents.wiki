Welcome to the AWS-Documents wiki!

1.)	What is difference between Region and Availability Zone?
Answer – Region: Region is a geographical locations over the Globe. Currently AWS is having 16 Regions.
Availability Zone: In any region, if a physical data center is available that location is called as availability zone. 
e.g. –Asia Pacific is a region and suppose few data center physically available in Asia Pacific (Mumbai). That is called the availability zone.

2.)	What is AMI? ( Amazon Machine Image)
Answer – IMO is an ISO image. There must be an ISO machine required to launch any type of instance in AWS.
And Typically AMI is created to deploy new servers. Let's say you need to scale from 3 to 300 nodes, then you can setup them using the same AMI.

3.)	How many steps are to perform EC2 provisioning?
Answer – There are 7 steps to perform the EC2 provisioning in AWS.

4.)	What is snapshot in AWS?
Answer – Snapshot is required to make AMI in AWS. Snapshots are point in time copy of the instance volume. Snapshot's are for backup and disaster recovery.

5.)	What is key pair in AWS?
Answer – It is a set of public and private key which require to connect any machine.

6.)	What is security group?
Answer – SG is like a firewall. It controls the traffic in and out at your instances.

7.)	What is 2/2 check in AWS?
Answer – While launching an EC2, process of initialization triggered. In 2/2 check there are basically two type of checks is being performed-
a.)	System check – H/W checks etc.
b.)	Instance check – VPC checks, networking etc.
8.)	Define the port range for SSH and HTTP?
Answer – SSH has port number 22 to connect any server
	   HTTP has the port number 80 to connect an apache.

9.)	What is the difference between EC2 and S3?
Answer – EC2 is a service on which an application is being hosted although S3 is a data Storage.
	
10.)	What do you understand by Public IP and Private IP?
Answer – Public IP: This can be accessible directly. It can be open in any browser.
	 Private IP: Those IP can’t be accessed directly which can be connected by using VPN services.

11.)	What is Elastic IP and how it would be chargeable in AWS?
Answer – Elastic IP is also known as the STATIC PUBLIC IP.
There can be maximum 5 elastic IP that can be created in single AWS account. If a company/Individual needs more than 5 elastic IP, company/Individual needs to connect with Amazon Support to increase and you have to pay additional for these elastic static IP. 

Charges on Elastic IP – If an elastic IP is being created, better to associate with an EC2 instance If it is not so, AWS will charge on hourly basis for that elastic IP. If it is associated with any running EC2, no charges will be applicable in normal purpose.
Also once the usage of EC2 is over and you stop the EC2 instance don’t forget to de-associate Elastic IP. If you are not going to de-associate/release, charges will be applicable even if the EC2 is in STOPPED state.

12.)	 What is load balancer and its different type?
Answer – Routing the traffic of any website/system to equitable manner to the available resources in order to make the efficiency of an application smoother and fast.

A load balancer serves as the single point of contact for clients. The load balancer distributes incoming application traffic across multiple targets, such as EC2 instances, in multiple Availability Zones. This increases the availability of your application. You add one or more listeners to your load balancer.

Ali  Click on a website(Flipcart.com)  A session has been created for Ali user over the load balancer  Now load balancer will allot a server based on the lesser load  Now Ali has a connection with an INSTANCE and Session.

Types of Load Balancer – 
a.)	Application Load Balancer - This LB is being used for Path based routing.
b.)	Network Load Balancer – As the name suggests, This LB is being used for PORT based routing. This supports all type of ports. It seems provide a dedicated port to communicate users to applications which are hosted on the servers/EC2. 
If hit to port 8086 it route to NodeJS
If hit 8080 route to Java.
Kisi service ka VPC endpoint configure kane ke liye use karte hain
Port mapping is possible into the network load balancer which was not possible in Classic LB.
c.)	Classic Load Balancer – It is a legacy load balancer. This is also worked on port based routing. It supports port 80 and 443.
Need to understand how Network based load balancer is different from Classic load balancer?

13.)	 What is auto scaling Group (ASG), its use case with examples and type of ASG?
Answer - Amazon EC2 Auto Scaling helps you ensure that you have the correct number of Amazon EC2 instances available to handle the load for your application. You create collections of EC2 instances, called Auto Scaling groups. 

Minimum Capacity, Desired Capacity and the Maximum Capacity – Based on the application’s requirement, criteria can be specified.
Please refer the below examples for the same - 
 

There are two type of Auto scaling group available into the AWS – 
•	Vertical and 
•	Horizontal ASG
Vertical ASG – In this type of ASG, no new AMI image of EC2 is being launched. Increment into the size of existing EC2 instance (e.g. instance EC2 from t2.medium to t2.large) as per the requirement and this is being available into the same EC2 instance to get that scaled up as and when required.
Horizontal ASG – An Additional EC 2(AMI Image) are attached with other EC2 instances based on the load and alerting from cloud watch new EC2 instance is being launched automatically to share the load
 
14.)	 What is the Launch Configurations and what is it roles?
Answer – We can say LC is a HEART of ASG.
LC is an EC2 Template in which all the required s/w are installed. We create an AMI (Amazon Machine Image) before launching Configuration, it’s better to have an AMI.

Whenever ASG become active, as per the count mentioned in the ASG, EC2 machine has been launched as per Minimum, desired and Maximum capacity per the load on the application. And ASG checks all the details into Launch configuration based on that ASG launches the EC2 Machines.


Cloud Watch – It is monitoring the load on the EC2 instances, If a certain percentage of threshold is crossed and based on the load on other 2 EC2 instances an additional EC2 instance will be launched by Auto scaling group and it can keep on adding the same type EC2 up to its maximum capacity. 

15.)	 How to create an instance using Bootstrap configurations?
Answer – It’s very simple we have to only update some line of code at step number 3. Put the code into Advance detailes into User data box –
#!/bin/bash
yum update -y
yum install httpd -y
service httpd start
chkconfig httpd on
cd /var/www/html
echo "<html><h1>This is Bootstrap commands </h1></html>" > index.html


Output – 
 

16.)	What is EBS Volumes?
Answer - An EBS volume can be attached to only one instance at a time, but multiple volumes can be attached to a single instance.

17.)	What is the use of Cloud init.log?
Answer – whatever script/commands are passed into the advance - > user data. It all stored at cloud init.log

18.)	 What is S3 bucket?
Answer – S3 stands for Simple Storage Service. 
S3 does object based storage now the question is what is Object based storage how we can under stand the object based storage? Lets try to understand about Object based storage …
To upload your data (photos, videos, documents etc.) to Amazon S3, you must first create an S3 bucket in one of the AWS Regions. You can then upload any number of objects to the bucket.
Since the S3 supports object based storage hence it can’t be mounted.
File storage - File storage, also called file-level or file-based storage, stores data in a hierarchical structure. The data is saved in files and folders, and presented to both the system storing it and the system retrieving it in the same format.
19.)	How many bucket anyone can create with his single account?
Answer - Amazon S3 provides APIs for creating and managing buckets. By default, you can create up to 100 buckets in each of your AWS accounts. 

20.)	How S3 configured to contain different type of objects?
Answer – Broadly we divide S3 storage into 3 type of storage class.
a.)	Archival storage class – DB ke backups jo SERVER par rakhe gaye hain, day to day archival data in zip form. AWS iske charges kam rakha hai. Agar kisi ko bhi iska data chahiye customer 24 hours pahle Devops engineer ko request kar sakta hai, jaisa ki yah urgent basis par serve nahi karta isi karan AWS iske kam charges leta hai. 
It’s also called GLACIER’s.
If someone wants to store 3-4 years old data. It’s best choice.

b.)	Frequently Storage Class – AWS iske adhik charges karta hai. Images, video User’s ke details etc are being kept here. It’s also called STANDARD Storage Class.
c.)	Infrequent Storage Class – Medium range types data kept here. Kisi bhi server ke logs etc.

21.)	How many steps are needed to create a S3 bucket?
Answer – There is 4 steps to create a S3 bucket in AWS.

22.)	What is CIDR?
Answer - CIDR (Classless Inter-Domain Routing, sometimes called supernetting) is a way to allow more flexible allocation of Internet Protocol (IP) addresses than was possible with the original system of IP address classes. 
As a result, the number of available Internet addresses was greatly increased, which along with widespread use of network address translation (NAT), has significantly extended the useful life of IPv4.

23.)	What is VPC and need of a VPC?
Answer - For example, you can create a public-facing subnet for your web servers that have access to the Internet, and place your backend systems such as databases or application servers in a private-facing subnet with no Internet access. You can leverage multiple layers of security, including security groups and network access control lists, to help control access to Amazon EC2 instances in each subnet.

24.)	What is subnet?
Answer – A segment of a VPC’s IP address range where you can place groups of isolated resources.
Individual resources (IP Address) range jo 1 hi subnet me rakhe ja sakte hain.
A large section of IP Address divided into chunks is known as subnets.
You can have 200 subnets per VPC.

25.)	What is NAT Gateway?
Answer – Private subnet me available resources(EC2) ko internet provide karne me NAT Gateway use karte hain.

26.)	 How to connect from one region to another region using VPC peering?
Creating in North Verginia Region -
Answer – 1.) Create a VPC (10.0.0.0/16)
	2.) Create a subnet (10.0.0.0/24)
	3.) Create a Route Table
•	Attach to VPC which made by step 1 
•	Create Internet Gateway(IGW) and add into the Route Table as per step 3. IGW se attach karne se ye VPC public me create ho jayega
•	Edit subnet associations and add create subnet(step 2)
4.) Launch an EC2 in above VPC and take security group (SSH and HTTP) 
 

Now create another connection at OHIO Region –
1.) Create a VPC (10.0.1.0/16)
	2.) Create a subnet (10.0.1.0/24)
	3.) Create a Route Table
Attach to VPC which made by step 1 
•	Create Route Table as per step 3. 
•	Edit subnet associations and add create subnet(step 2)
4.) Create EC2 and select Security group as per the PUBLIC IP not 0.0.0.0/0
 

Now Create a Peering connection at OHIO region where we have launched the PRIVATE VPC.

Accept request at North Verginia region .
Add public IP with Peering connections ID as per below 
 
AKIASM2G2YEOZVMKELRW
Ma+1IG0eqO/u6u8v8xXMQU6DTrYAZynf8Dhm4hXk

 	Now copy Private.pem(EC2 jo Private subnet me hai) to /home/ec2-user as private-oh-ali.pem  in Public EC2 from my local /c/SSH
And as per below command use this .pem to login to PRIVATE EC2.

