# AWS-Cloud-Service-Models-Shared-Responsibility-Lab
this is short lab for beginners to have a small grasp over AWS and cloud models 

## Overview

Hands-on cloud security lab completed using the AWS Academy Learner Lab environment. Explored AWS cloud service models (IaaS, PaaS, SaaS), analyzed the AWS Shared Responsibility Model, and reviewed foundational cloud security concepts including IAM, security groups, managed databases, and customer vs provider security responsibilities.

###                          Lab Scenario
You have joined a company that recently migrated its infrastructure to AWS.
As a junior cloud security analyst, your task is to:
• Identify cloud service models used by the organization
• Understand who is responsible for security “in” the cloud vs “of” the
cloud
• Review basic security-related settings available in AWS


 

## Part B: Identifying Cloud Service Models in AWS

### Step 2: Identify an IaaS Service (EC2)
 

•	Service Name : Amazon EC2 
•	The cloud model is : Iaas (infrastructure as a service)
•	It is considered as a Iaas because it is a 2 sides responsibility. First , the provider has on their premise the servers, the virtualization the networks, they are the ones in charge of these. But the customers on the other hand are in charge of only the applications , configurations and have the flexibility of scaling vertically ( adding more capacities ) and horizontally (adding servers) as discussed in the course

### Step 3: Identify a PaaS Service (RDS)
   


•	Service Name: Amazon RDS (relational database service)
•	Cloud Model: PaaS
•	One security responsibility handled by AWS: datacenter security management 
•	One responsibility handled by the customer: implementing a web application firewall

### Step 4: Identify a SaaS Example 


•	SaaS example : Slack
•	Why users have least security control in SaaS : because the providers takes care of the infrastructure , the operating systems , the applications ,the network and users cannot modify these . Users role only stops at authentication and using the platform . 

## Part C: Shared Responsibility Model


### Step 5
 

•	The provider(AWS) is responsible for physical data centers
•	The customer manages both IAM users and permissions
•	And also data encryption is the responsibility of the customer

## Part D: Reflection & Security Awareness


1.	Misconfiguration is the door to most vulnerabilities’ exploitation . when you look at it , for example if you by mistake give a privilege to the wrong one and they happen to be a threat , they will easily leverage it . Or if you make a data to be viewed by more than it should be. And since in Iaas users are responsible for many parts of it , these flaws open regularly with firewalls , IAM permissions , or exposing data publicly .

2.	IaaS offers most control to the customers but the responsibility is more extensive as well because the users has to take care of the security for most parts, they have full control over the virtual machines , the operating systems. they have to do many patches , ensuring regular configurations . and also ensure their data handling meet with the regulatory requirements . 
