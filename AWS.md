# AWS Fundamentals
- AWS regions : Contains collection of data centers. Eg: ap-south-1(Asia pacific Mumbai)
- Availability zones: Each AWS region has many availability zones. Each AZ is a cluster of data centers.
- ### IAM (Identity and Access Management)
   - User, groups and roles.
   - Policies in JSON format defines the permission for User, groups and roles.
   ![image](https://user-images.githubusercontent.com/33754197/103194785-aca41d00-4906-11eb-81fe-397865fb6f51.png)
- ### Amazon Elastic Compute Cloud(EC2)
   - Capabilites:
      - Renting virtual machines(EC2)
      - Storing data on virtual drives(EBS)
      - Distributing load across machines(ELB)
      - Scaling service using Auto scaling group(ASG)
  #### EC2 Create new instance and login to instance
    - Create new instance.
    - Download .pem file.
    - ssh to box : ssh -i ec2-1.pem ec2-user@<IP>
  #### EC2 Security Groups
    - Security groups act as firewall on "EC2" instance.
    - They regulate:
       - Access to ports.
       - Authorized IP ranges - IPv4 and IPv6
       - Control of inbound network (from others to the instance)
       - Control of outbound network (from instance to others)
  #### EC2 IP internal and external
     - EC2 machine comes with
     - Private IP for the internal AWS network
     - Public IP for www or ssh to AWS instance.
     - Whenever we restart the EC2 machine, the public IP will change.
     - We can asssign an elastic IP which remains constant even if we start/stop EC2 instance.
  #### Run Apache Server in Amazon EC2
     - sudo su (Run as root user for installing service)
     - yum update -y (Keep all linux packages updated)
     - yum install httpd.x86_64 (Install httpd Apache HTTP server)
     - systemctl start httpd.service ( Start http server)
     - systemctl enable httpd.service ( Add http to systemd)
  #### EC2 user data
     - Section to input startup script while launching an EC2 instance.
     - It will be run only once while instance is launched.
     - We can add apache server installation as part of startup script.
  #### EC2 instance types
     - On demand - Book an instance whenever you need.
     - Reserved instance - Reserve an instance for a period of time (Reserved, Convertible reserved(change the instance config), Scheduled(eg: once a week)
     - Spot instance - On the spot book an instance but it might go out of hand if the price paid is less than current spot price.
     - Dedicated host instance - Complete physical server booked for a period of time.
  #### EC2 Elastic Network Interface(ENI):
     - Network card which can be attached to an instance, so that it has another private IPV4 address.
  #### Amazon Machine Image 
     - Using AMIs we create EC2 instances.
     - Instead of creating EC2 user data for further customisation, we can create a custom AMI for our use.
 #### EC2 load balancing
    - Horizontal scaling needs load balancer.
    - Each EC2 instance should expose a health check API. Load balancer keeps on polling the health check status of all EC2 instances in cluster.
    - **Three types of Load balancers**
     - Classic load balancer (2009) - TCP, HTTP, HTTPS.
     - Application Load balancer (2016) - HTTP/2 and Websocket
     - Load balancing to different machines and also to different applications in same machine. Good for using Docker instance.
       - Supports routing based on : path in URL, query strings and hostname.
       - Network Load balancer(NLB) - Forwards TCP and UDP traffic to instance. Handles millions of requests per second.
       - Load balancer Stickiness- Same client is always redirected to same instance behind load balancer for a period of time using sticky cookie.
       - Load balancer Certificates - We can upload SSL certificates in ACM (AWS certificate manager).
       - Load balancer uses SNI(Server name indication) to host multiple certificates under a single IP. Server Name Indication (SNI) is an extension to the Transport Layer Security (TLS) computer networking protocol by which a client indicates which hostname it is attempting to connect to at the start of the handshaking process.[1] This allows a server to present multiple certificates on the same IP address and TCP port number and hence allows multiple secure (HTTPS) websites (or any other service over TLS) to be served by the same IP address without requiring all those sites to use the same certificate.
    - Connection Draining/Deregistration Delay: When a EC2 instance health check fails, load balancer waits for connection drain period(default 300 S). All new requests are directed to the other healthy EC2 instance.
    - Auto Scaling groups : We can create a cluster of instance with an AMI template. We can increase the number of instances belonging to ASG. We can also automate scale in/out using cloudwatch alarms may be based on CPU utilization %.

  #### EBS (Elastic block store)
   - Each EC2 instance has a root volume which will be gone once EC2 instance is terminated.
   - We can attach external persistent volume to the instance called Elastic block store(EBS)
   - EBS is a network drive not physical drive and needs to be in same AZ as the EC2 instance.
   - There are different types of EBS:  
        - gp2: General purpose Volume(Cheap)
        - IO1: Provisioned IOPS(expensive)
        - st1: Throughput optimized HDD
        - sc1: Cold HDD, Infrequently accessed data.
   - EC2 instance store is physical drive attached to few types of  EC2 instance, which will be persisted only during reboots but not when EC2 instance stops or terminated. Instance store offers higher throughput than EBS as it is physically attached to EC2 instance. 
   - Amazon also provides EFS (Elastic file system) which can be shared across multiple instances in different AZs.

  #### RDS (AWS Relational database service)
    - Amazon provides RDS for managing SQL based DBs - mysql, postgresql, oracle and Aurora(Amazon's DB)
    - RDS provides provision for Read replica DB, which is a replica of main DB for read only access. Eg: A production DB with a Read replica DB, wherein read replica DB can be used for reporting application.
    - RDS provides provision for sync replication across multi AZ. A replica of entire DB for backup on same DNS name. If the main DB goes down, the replica DB can be used.
  #### ElasticCache
     - AWS provides ElasticCache managed service for caching. It supports REDIS and Memcached.
     - REDIS supports caching being replicated in multiple nodes in different AZ. Memcached caches across multiple nodes called sharding.
     - Types of caching:
         1. Lazy loading - User cache hit, Not found in cache, Read from DB, Write into Cache.  (Slow read operation, Less Cache churn)
         2. Write through -  Write data to DB, Also Write to Cache. (Fast read operation, More cache churn)
     - Caching can be used to store session data across multiple EC2 instances or for DB Caching.

 #### Route 53 (Managed Domain name system)
   - Route 53 provides managed DNS.
   - Folowing services are provided by Route 53:
      1. A: hostname to IPV4
      2. AAAA: hostname to IPV6
      3. CNAME: hostname to hostname
      4. Alias: hostname to AWS resource
     ![image](https://user-images.githubusercontent.com/33754197/103341981-57a30b00-4aae-11eb-8261-bd2360729e78.png)

#### VPC Fundamentals
   - Two types of network - Public and Private network.
   - All the EC2 instance are visible to internet if they are in public network. Internet Gateway connects the devices to WWW.
   - In a private subnet, the devices are connected to NAT(Network address translator) which connects to internet gateway.
   - Security: 
     1. At EC2 instance level, we have security groups which provides firewall rules.
     2. At subnet level, NACL (Network access control list), provides firewall rules at one or more subnet level. 

#### Amazon S3
   - S3 can be used to store data.
   - It stores data in buckets based on unique keys.
   - It also supports versioning.

#### AWS CLI
  - Instead of operating through AWS management console, we can use AWS CLI.
  - Configure AWS CLI on MAC using : aws configure 

#### AWS Elastic Container Service (ECS)         
  - ECS clusters is a cluster of EC2 instance having ECS agent(Docker container).
  - ECS is a container orchasteration service which manages all containers.
 