# scalable-wordpress-blog
A real-world AWS CloudFormation project that automates the deployment of a scalable WordPress blog using Infrastructure as Code (IaC) — featuring VPC, EC2, RDS, and security best practices.


##  Author  
 Israel Cally   — Cloud & DevOps Enthusiast | AWS | Infrastructure as Code | Python | Linux  



#  Project Overview  

This project demonstrates how I used   AWS CloudFormation   to deploy a   fully functional and scalable WordPress blogging platform   using   Infrastructure as Code (IaC)   principles.  

All infrastructure — including networking, compute, and database components — was defined in a single YAML template and deployed automatically using AWS CloudFormation.  

This project helped me understand how modern DevOps teams use IaC to achieve   consistency, automation, and repeatability   in production environments.



#  What I Built  

Using CloudFormation, I provisioned:  
- A   custom VPC   with public and private subnets.  
- An   EC2 instance   hosting WordPress in the public subnet.  
- A   MySQL database (RDS)   in private subnets across multiple Availability Zones.  
-   Security Groups   for web and database layers following least-privilege access rules.  
-   Networking components   including Internet Gateway and Route Tables.  

All resources were automatically created and configured via one CloudFormation template (`wordpress-stack.yaml`).


#  My Learning Objectives  

Through this hands-on project, I aimed to:  
- Practice   Infrastructure as Code (IaC)   with AWS CloudFormation.  
- Automate deployment of interdependent AWS services.  
- Understand   network isolation and security best practices  .  
- Apply   parameterization   for reusable and flexible templates.  
- Learn how to manage, update, and delete CloudFormation stacks safely.  



#  Architecture Overview  

Internet
   |
   ↓
Internet Gateway
   |
   ↓
Public Subnet (10.0.1.0/24)
   |
   ↓
EC2 Instance (WordPress Web Server)
   |
   ↓
Private Subnets (10.0.2.0/24, 10.0.3.0/24)
   |
   ↓
RDS MySQL Database


  Key Design Principles  
- The   web server   runs in a public subnet for accessibility.  
- The   database   is isolated in private subnets for security.  
- All traffic flows are tightly controlled through   security groups  .  
- Multi-AZ configuration improves availability and resilience.  



#  Technologies & Tools  


 Cloud Provider ---   Amazon Web Services (AWS)   
 Infrastructure as Code ---    AWS CloudFormation (YAML)   
 Compute  --- EC2 (Amazon Linux 2023)   
 Database  --- Amazon RDS (MySQL 8.0)   
 Networking  --- VPC, Subnets, Route Tables, Internet Gateway   
 Security ---  Security Groups, IAM Permissions   
 Automation  ---  UserData Bash Scripts   
 Monitoring  ---  CloudFormation Stack Events   


#  Deployment Workflow  

## AWS Console  
1. Created an   EC2 Key Pair  .  
2. Navigated to   AWS CloudFormation → Create Stack → With New Resources  .  
3. Uploaded the `wordpress-stack.yaml` template.  
4. Set parameters (KeyName, DBUsername, DBPassword).  
5. Deployed and monitored the stack until   CREATE_COMPLETE  .  



#  Testing the Deployment  

Once the stack creation was complete, I retrieved the   WordPress site URL   from the   CloudFormation Outputs tab   and accessed it 

I then completed the WordPress setup (language, site title, admin credentials) and verified the deployment.


#  Key Concepts I Applied  
- Used to dynamically reference and fetch resource attributes. 
- Ensured EC2 instance creation waited for the RDS setup to complete. 
- Enabled reusability of the template with variable input values. 
- Automated EC2 configuration and WordPress installation. 
-  Hid sensitive database passwords from console output. 



# Security Implementation  

- Database hosted   only in private subnets  .  
- EC2   Security Group   allows only ports   22 (SSH)   and   80 (HTTP)  .  
- RDS   Security Group   allows only   3306 (MySQL)   from the EC2 SG.  
-   IAM permissions   limited to essential actions.  
-   Automated RDS backups   with a 7-day retention period.  



#  Project Outcome  

By completing this project, I:  
- Gained hands-on experience with   real AWS automation workflows  .  
- Learned to manage   multi-tier architecture   using CloudFormation.  
- Understood the   relationship between networking, compute, and storage  .  
- Strengthened my foundation in   security, automation, and scalability  .  


#  Future Improvements  

- Add   Auto Scaling Group (ASG)   for dynamic scaling.  
- Integrate an   Application Load Balancer (ALB)  .  
- Configure   SSL/TLS (HTTPS)   using ACM certificates.  
- Add   CloudWatch alarms   for EC2 and RDS health.  
- Explore   multi-region deployments   for higher availability.  



#  Best Practices Followed  

- Version-controlled Infrastructure as Code (IaC).  
- Security-first design and subnet isolation.  
- Modular, parameterized, and reusable template.  
- Clear documentation and tagging for all resources.  



Working on this CloudFormation project helped me move from manually configuring AWS resources to   automating full environments with code  .  
It gave me confidence in understanding how cloud infrastructure fits together — and how DevOps teams maintain consistency, scalability, and security using Infrastructure as Code.  

This project represents my growing expertise and enthusiasm for   Cloud Engineering and DevOps  .



 Learn More:   [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
