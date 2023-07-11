# Welcome to the deploying-static-website-aws wiki!

The goal of this project is to deploy a static website on AWS using a two-tier infrastructure architecture, with an Application Load Balancer (ALB) distributing traffic to web servers located in private subnets. The website will be deployed using an Auto Scaling Group (ASG) with a custom template for scalability. An A record in Route 53 will be used to map the website's URL with an existing domain, and an SSL certificate has already been generated for secure communication. Here's an overview of the steps involved:

<img width="729" alt="Screenshot 2023-07-11 at 08 05 44" src="https://github.com/tinashem-hub/deploying-static-website-aws/assets/62337915/3fbf039b-3d60-4bf9-a363-253a046e6a2b">


1. Create VPC: Start by creating a new Virtual Private Cloud (VPC) to house your infrastructure. Define two public subnets and two private subnets within the VPC. Public subnets will be used for the ALB, and private subnets will host the web servers.

2. Create Security Groups: Set up security groups for the ALB and web servers. Configure inbound rules to allow HTTP and HTTPS traffic for the ALB, and only allow necessary traffic (e.g., SSH for administration) for the web servers.

3. Set Up ALB: Create an Application Load Balancer (ALB) and assign it to the public subnets. Configure the ALB to listen for incoming HTTP/HTTPS traffic and distribute it to the web servers in the private subnets. Set up appropriate target groups and health checks for the ALB.

4. Launch Web Servers with ASG: Launch EC2 instances to serve as web servers in the private subnets. Create an Auto Scaling Group (ASG) with a custom template that defines the desired configuration for the instances, including the installed web server software. The ASG will automatically launch and manage instances based on scaling policies and health checks.

5. Configure ALB Target Group: Create a target group for the web servers and add the ASG as the target for the group. Define the appropriate health checks to ensure the ALB can route traffic to healthy instances managed by the ASG.

6. Route53: Set up a Route53 hosted zone and create an A record that maps the website's URL with the ALB's DNS name. This will allow visitors to access the website using the existing domain name.

7. SSL Certificate: Associate the SSL certificate with the ALB to enable secure communication over HTTPS. This ensures that the website is accessed securely using SSL/TLS encryption.

8. Test and Monitor: Test the website's accessibility by accessing it through the custom domain and checking for SSL security. Monitor the ALB's health checks, ASG scaling, and server metrics to ensure the infrastructure is performing as expected
