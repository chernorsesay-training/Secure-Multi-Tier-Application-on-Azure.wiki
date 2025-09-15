# Project Overview: What I Built
The final result is a classic three-tier architecture, which is a common setup for web applications. I designed it to have three distinct parts:

* The Web Tier, which is where the public-facing website lives. I used a Linux VM for this.

* The Application Tier, which is the middle layer that handles the business logic and talks to the database. I used a Windows Server VM here.

* The Data Tier, which is the backend where all the application's data is stored. For this, I deployed a Linux VM with a MySQL database.

I didn't just build the application; I focused on making it secure and scalable, which is the most important part of cloud engineering.

## Step-by-Step Guide: How I Did It
### Phase 1: Building the Foundation
First, I had to lay the groundwork. I started in the Azure portal by creating a Resource Group. I think of this as a dedicated folder that holds all of my project's resources. This makes it super easy to manage and, later, to delete everything at once if I need to.

Inside that Resource Group, I created a Virtual Network (VNet). This is my own private, isolated network in the cloud. It's the secure space where all my VMs would live. The key part here was segmenting the network into three dedicated subnets: one for the web servers, one for the application servers, and one for the database servers. This separation is fundamental for security.

### Phase 2: Deploying the Compute
With the network in place, I moved on to deploying the virtual machines. I deployed my public-facing Linux VM into the WebSubnet. Then, I deployed the Windows Server VM for my backend into the AppSubnet. Finally, I put the Linux VM for the MySQL database into the DataSubnet. The crucial step during this phase was to not open any public inbound ports like SSH or RDP. This keeps the VMs completely locked down from the internet, which is a major security best practice.

### Phase 3: Securing Everything
This was the most important phase. My goal was to lock down all access and only allow necessary traffic.

* Azure Bastion: To securely manage my VMs without opening ports, I used Azure Bastion. This service acts as a secure "jump box," allowing me to access my VMs using RDP and SSH directly from my web browser. It was a single, secure entry point that eliminated the need to expose any public management ports.

* Network Security Groups (NSGs): I used NSGs as my virtual firewalls for each subnet. I configured them to control exactly what kind of traffic was allowed in and out.

*  1. For the WebSubnet, I only allowed inbound traffic from the public internet on port 80 (for the website) and from Azure Bastion on port 22 (for my SSH access).

* 2. For the AppSubnet, I created a rule that only allowed traffic from the WebSubnet. This means a direct internet request couldn't reach the application servers—it had to go through the web servers first.

* 3. For the DataSubnet, I made it the most secure by allowing traffic only from the AppSubnet on the MySQL port (3306), completely blocking all other traffic.

* Global Secure Access (GSA): Finally, I took security a step further with Global Secure Access (GSA). Instead of using a traditional VPN to manage my network, I configured GSA to provide a secure, "Zero Trust" connection. This allows my local machine to securely connect to my VMs' private IP addresses without ever touching the public internet, providing a modern, granular way to manage the infrastructure.

### Phase 4: Making It Scalable
For the web tier, I wanted to ensure the application could handle traffic spikes. I set up an Azure Load Balancer to act as a traffic cop, distributing incoming requests evenly across the web servers. Then, I configured a Virtual Machine Scale Set. This is a powerful feature that automatically adds more Linux VMs to the web tier when the CPU usage gets too high, ensuring the site remains available and responsive under heavy load.

#### Learning Outcomes: What I Gained from the Project
Completing this project was an invaluable experience. It gave me hands-on practice in several key areas that are essential for any cloud engineer:

* I learned to design and build a robust, multi-tier architecture from scratch.
* I gained practical experience with Azure's core services, including VMs, networking, and security.
* I learned how to implement Zero Trust security principles using NSGs, Azure Bastion, and Global Secure Access to lock down an environment.
* I demonstrated my ability to build scalable and highly available systems using load balancing and VM Scale Sets.

This project now serves as a great portfolio piece to show that I can not only deploy resources but also design a secure and reliable cloud environment.
