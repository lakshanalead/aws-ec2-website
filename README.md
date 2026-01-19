Project 2
# AWS EC2 Nginx Web Server Project

This is my **second project** as part of my hands-on learning journey with cloud computing and web server deployment. It was an exciting and challenging experience that allowed me to explore **AWS infrastructure**, **EC2 instance setup**, and **website deployment** in a real-world environment.

---

## Project Overview

In this project, I deployed a simple website using **AWS EC2** with **Ubuntu Server** and **Nginx**. My goal was to create a functioning web server, understand networking within AWS, and gain practical experience in cloud deployment and version control.

The main objectives were:  

- Launch an **EC2 instance** in a public subnet  
- Set up a **custom VPC** and configure **internet access**  
- Install **Nginx** and deploy website files  
- Push the project to **GitHub** for version tracking  
- Gain confidence in **troubleshooting common cloud issues**

---

## Steps I Followed (Hands-On)

1. **VPC and Subnet Setup**  
   I began by creating a custom **VPC** and a **public subnet** to ensure that my EC2 instance would have internet access. I also attached an **Internet Gateway** and set up the **route table** to allow traffic to flow properly.  

2. **Security Group Configuration**  
   Configuring the firewall was a critical step. I created a **security group** that allowed SSH for remote access and HTTP for the website. This gave me insight into how cloud security is applied at the network level.  

3. **EC2 Instance Launch**  
   I launched an **Ubuntu Server 22.04 LTS** instance within the configured subnet. Connecting to the server via SSH was a learning curve, especially handling **key permissions**, **elastic IPs**, and **SSH troubleshooting**.  

4. **Installing Nginx**  
   On the EC2 instance, I installed **Nginx** using the package manager. Restarting the service and ensuring that the default web page was accessible taught me how servers handle web traffic and how configuration changes take effect immediately.  

5. **Deploying Website Files**  
   I moved my website files into `/var/www/html` and configured the structure for clarity. Removing default files and placing my project files gave me hands-on experience with Linux filesystem permissions and server directories.  

6. **GitHub Integration**  
   Using Git, I initialized the project repository and pushed my website files to GitHub. Setting up SSH keys and resolving push errors was challenging but extremely educational — I learned how version control interacts with cloud instances in practice.  

---

## My Hands-On Experience

This project was much more than following steps; it was a **learning experience** in troubleshooting, problem-solving, and adapting to real-world challenges. Some of the highlights include:  

- Debugging SSH connection failures and understanding why security group settings or IP assignments affect connectivity.  
- Fixing Git push errors caused by permissions and branch mismatches.  
- Learning the importance of **ownership and access rights** in Linux for a smooth deployment.  
- Realizing how small misconfigurations in VPC, subnets, or routes can break connectivity, and how to systematically resolve them.  

Each issue taught me **patience, attention to detail, and the value of experimenting safely**. By the end of this project, I was able to deploy a functional website accessible over the internet and have a full backup of my project on GitHub.

---

## Conclusion

This project reinforced the importance of **hands-on learning**. While theory is helpful, actually launching servers, configuring network components, installing software, and pushing changes to GitHub made me **confident and curious** to explore more advanced cloud deployments.  

It has been a **rewarding journey**, and I feel more prepared for future projects in cloud computing and DevOps. I’m excited to continue experimenting with AWS services, exploring scalability, and learning best practices for secure and efficient deployments.

---

## Key Learnings

- AWS VPC, subnets, and internet gateways  
- EC2 instance management and Nginx deployment  
- Linux filesystem, permissions, and server structure  
- Git and GitHub integration with SSH keys  
- Troubleshooting real-world connectivity and permission issues  
- Importance of documenting steps and maintaining version control

