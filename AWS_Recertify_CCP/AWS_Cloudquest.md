# Build AWS Solutions as a Cloud Practitioner in the city for your Customer

- Each solution I build will solve a business problem in the city.

## First Topic - Cloud Computing Essentials

- *1st Problem: Improve website reliability by migrating to Amazon S3 static website hosting? Can you architect the solution to it?*

- AWS Global Infrastructure - 35 geographic regions and 100+ availability zones (AZ). A geographic region has at least 2 AZs.
- Amaons S3 provides storage and retrieval of any amount of data from anywhere on the web. Use a bucket policy (JSON Format) to secure an S3 bucket because access to the S3 bucket and it's contents is controlled through permissions, which are defined in a bucket policy. Resource-based policies and user policies.
- In S3, data is stored as objects (files and their associated metadata) within containers called buckets.
- Enable static website hosting on the S3 bucket.
- Test access to the webpage hosted on Amazon S3.

- Solution: Rename the object (The root directory - HTML file) in the S3 Bucket.

### Second Topic - Cloud First Steps

- *2nd Problem: The island stabilization team wants to increase the reliability and availability of its current stabilization system. Can you deploy the stabilization system across two EC2 instances in separate Availability Zones?*

- Solution: Launch an EC2 instance with a user data script to display the instance details in a browser.

#### Third Topic - Computing Solutions

- *3rd Problem: The school wants to upgrade its class scheduling system, currently running on an Amazon EC2 instance, to provide greater computing power and memory capacity.*

- Solution: Scale up the Amazon EC2 instance by selecting a larger instance type to enhance the application's performance.

##### Forth Topic - Networking Concepts

- *4th Problem: The bank wants to establish a network architecture that securely controls communication between its internal resources and the internet.*

- Network Architecture: Internet -> Internet/NAT Gateway -> Router -> VPC (Public/Private Subnet -> Security Group -> Web/DB Server)

- Solution: Configure VPC networking components, including routing tables, an internet gateway, and security groups, to enable secure internet connectivity. Change the security group rules to allow traffic, over port 3306, into the DB Server.

##### Fifth Topic - Cloud Economics

- *5th Problem: The surf shop wants a cost estimate for scalable cloud architecture to support their online store.*

- Solution: Create a cost estimate for a varying Amazon EC2 architecture based on peak demand.

- '<https://calculator.aws/#/estimate?id=9d06b568def6d90f0ed0be1ad5d6e7c7761f33e0>'

###### Sixth Topic - Databases in Practice

- *6th Problem: The insurance company wants to help its database administrators spend less time in operational tasks, such as patching and managing database infrastructure. They also want a solution that improves database availability and efficiency.*

- Solution: Migrate to Amazon RDS to automate routine database administration tasks, while implementing Multi-AZ deployment and read replicas to provide high availability and improve performance.

- Create a read replica of your primary database by using a db.t3.xlarge instance.

##### Seventh Topic - Connecting VPCs

- *7th Problem: The Marketing team wants to maintain separate network environments for each department while ensuring they can still communicate with one another.*

- Solution: Implement VPC peering to enable communnication betweek VPCs, allowing Marketing and Developer EC2 instances to access the Financial Services server in the Finance VPC.

- Configure VPC peering (Route table) between Marketing and Finance networks. Security groups still needed to allow the traffic between VPC peering connection.

##### Eight Topic - First NoSQL Database

- *8th Problem: The streaming entertainment company wants to collect viewer behavior data in a high-performance, scalable database to enhance its streaming features.*

- Solution: Implement Amazon DynameDB to store and process viewer behavior data, including content consumption and devide analytics.

- Create a new item in XX table with a unique userId value and create a Number attribute called "rating" in the record.

##### Ninth Topic - File Systems in the Cloud

- *9th Problem: The pet modeling agency wants a way to share files across its branch offices without managing physical storage infrastructure.*

- Solution: Implement Amazon EFS to provide a fully managed, scalable file system that can be accessed across multiple branch locations.

- 'sudo mount -t efs -o tls fs-0f402550a4d53d2dd:/ efs'

##### Tenth Topic - Core Security Concepts

- *10th Problem: The stock exchange wants to restrict support engineers' system access to only those actions required for their specific roles, enhancing overall security controls.*

- Solution: Implement IAM groups with least-privilege permissions to control support engineers' access to AWS resources.

##### Eleventh Topic - Auto-Healing and Scaling Applications

- *11th Problem: The gaming café wants to implement auto-healing servers and restrict users to a specific provisioning capacity.*

- Solution: Configure scheuduled scaling rules for an EC2 Auto Scaling group.

##### Twelfth Topic - Highly Available Web Applications

- *12th Problem: The travel agency wants to make sure their web application remains available to customers even if some system components fail.*

- Solution: Deploy the web application across multiple AZs with an application load balancer and health checks to provide high availability.

- Configure the existing Auto Scaling group to include a new EC2 instance in a third Availability Zone.

##### Troubleshoot an AWS Cloud Architecture

- Examine the challenge description and address each task to successfully complete this lab.

- Final 6 challenges across AWS EC2, ELB, S3, DynamoDB, IAM, and RDS.
