# Project Overview: What I Built
The final result is a classic three-tier architecture, which is a common setup for web applications. I designed it to have three distinct parts:

* The Web Tier, which is where the public-facing website lives. I used a Linux VM for this.

* The Application Tier, which is the middle layer that handles the business logic and talks to the database. I used a Windows Server VM here.

* The Data Tier, which is the backend where all the application's data is stored. For this, I deployed a Linux VM with a MySQL database.

I didn't just build the application; I focused on making it secure and scalable, which is the most important part of cloud engineering.

## Step-by-Step Guide: How I Did It
### Phase 1: Building the Foundation
First, I went into the Azure portal and created a Resource Group to hold all my project resources. This made it easy to keep everything organized and manage it all in one place.

Next, I created a Virtual Network (VNet). This is my private, isolated network in the cloud. Inside that VNet, I created three separate subnets to keep my different application tiers completely isolated:

* WebSubnet
* AppSubnet
* DataSubnet

### Phase 2: Deploying the Compute
With the network ready, I began deploying the virtual machines (VMs) for each layer of my application. I did this with security as the top priority.

* I deployed a Linux VM into the WebSubnet for my web servers. I used SSH public key authentication and made sure to not open any public inbound ports during creation.

* I then deployed a Windows Server VM into the AppSubnet for my application backend. Just like the Linux VM, I chose a password for authentication and made sure no public inbound ports were open.

* Finally, I deployed another Linux VM into the DataSubnet and installed a MySQL server on it.

### Phase 3: Securing Everything
This was the most important phase. My goal was to lock down all access and only allow necessary traffic.

* I deployed Azure Bastion: To securely manage my VMs without opening ports, I used Azure Bastion. This service acts as a secure "jump box," allowing me to access my VMs using RDP and SSH directly from my web browser. It was a single, secure entry point that eliminated the need to expose any public management ports.

* Network Security Groups (NSGs): I used NSGs as my virtual firewalls for each subnet. I configured them to control exactly what kind of traffic was allowed in and out.

* For the WebSubnet, I only allowed inbound traffic from the public internet on port 80 (for the website) and from Azure Bastion on port 22 (for my SSH Management access).
* For the AppSubnet, I created a rule that only allowed traffic from the WebSubnet. This means a direct internet request couldn't reach the application servers—it had to go through the web servers first. The AppSubnet-NSG only allows traffic from the WebSubnet and my RDP traffic from the Bastion subnet.
* For the DataSubnet, I made it the most secure by allowing traffic only from the AppSubnet on the MySQL port (3306) and my SSH traffic from the Bastion subnet, completely blocking all other traffic.
* Global Secure Access (GSA): Finally, I took security a step further with Global Secure Access (GSA). Instead of using a traditional VPN to manage my network, I integrated Global Secure Access (GSA): I activated GSA in my Microsoft Entra admin center and installed the client on my local machine. I then configured GSA to route traffic to my VMs' private IP addresses. This gave me a secure, Zero Trust connection to my environment, which is a modern and highly secure alternative to a traditional VPN.

### Phase 4: Making It Scalable
Finally, I made the web tier scalable and highly available.

* I created an Azure Load Balancer to distribute incoming web traffic across my web servers. I also created a backend pool for my Linux VMs and configured the load balancing rules to direct traffic to them.

* I implemented a Virtual Machine Scale Set for my web servers. I configured it to automatically add or remove VM instances based on CPU usage. This ensures my application can handle traffic spikes without any downtime.

### Learning Outcomes: What I Gained from the Project
Completing this project was an invaluable experience. It gave me hands-on practice in several key areas that are essential for any cloud engineer:

* I learned to design and build a robust, multi-tier architecture from scratch.
* I gained practical experience with Azure's core services, including VMs, networking, and security.
* I learned how to implement Zero Trust security principles using NSGs, Azure Bastion, and Global Secure Access to lock down an environment.
* I demonstrated my ability to build scalable and highly available systems using load balancing and VM Scale Sets.

This project now serves as a great portfolio piece to show that I can not only deploy resources but also design a secure and reliable cloud environment.Welcome to the Secure-Multi-Tier-Application-on-Azure wiki!
