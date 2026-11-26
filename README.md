# Linux, Networking & Cloud Infrastructure

**Module 02 | 07/11/2026 – 11/11/2026 | Level: Beginner**

## Overview

This project documents my hands-on work deploying and securing an Ubuntu Linux server on AWS. It covers Linux fundamentals, networking, and cloud infrastructure, ending with a working Nginx web server.

## Objectives

1. Learn Linux CLI operations, files/permissions, users, groups, process management, services, and SSH keys.
2. Learn IP addressing, DNS setup, ports, firewalls, and security group configurations.
3. Deploy a Linux server: Create VM → Configure Linux → Secure Access → Deploy Service → Test Connectivity.

## Tech Used

- **Cloud Provider:** AWS (EC2)
- **OS:** Ubuntu 24.04 LTS
- **Instance type:** t3.micro
- **Region:** us-east-1 (N. Virginia)
- **Storage:** Default
- **Service deployed:** Nginx

## Steps Performed

### 1. Created the Virtual Machine

I launched an EC2 instance using the Ubuntu 24.04 AMI with the t3.micro instance type and the default storage size. I created a key pair in AWS to use for secure access to the instance. The instance list below shows the server in the running state.

![Instance running](screenshots/01-instance-running.png)

### 2. Configured Linux (CLI, Users, Services)

Once connected to the server, I practised basic Linux CLI operations: checking the current user, creating and listing directories, and navigating the file system. I also created a new user and checked that the SSH service was running.

```bash
whoami                  # show the current user
mkdir project-files     # create a directory
dir                     # list directory contents
cd project-files        # move into the directory
sudo adduser devuser    # create a new user account
systemctl status ssh    # check the SSH service status
```

### 3. Secured Access with SSH Keys

I generated a key pair in AWS when creating the instance. AWS keeps the public key on the server, and I keep the private `.pem` file, which is never shared or uploaded. I connected to the server using **EC2 Instance Connect** from the AWS Console (see the Challenges section for why).

### 4. Configured Networking and Firewall

I configured the instance's security group to follow the principle of least privilege, allowing only the traffic the server needs:

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| SSH  | TCP      | 22   | My IP only |
| HTTP | TCP      | 80   | Anywhere (0.0.0.0/0) |

For addressing, I used the **public DNS name** provided by AWS rather than a custom domain.

![Security group inbound rules](screenshots/02-security-group-rules.png)

### 5. Deployed Nginx

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

The status output shows Nginx as **active (running)**.

![Nginx status](screenshots/03-nginx-status.png)

### 6. Tested Connectivity

With port 80 open in the security group, I visited the server's public address in my browser and saw the default **"Welcome to nginx!"** page, confirming the service was deployed and reachable from the internet.

![Nginx welcome page](screenshots/04-nginx-welcome-page.png)

## Challenges & How I Solved Them

### Unable to SSH from my Windows laptop

**Problem:** SSH from my Windows laptop failed with an "unprotected private key file" warning because the `.pem` file's permissions were too open. On Linux/macOS this is fixed with `chmod 400`, but on Windows the equivalent is `icacls`. My attempt at the `icacls` command returned an **"Invalid parameter"** error.

**Cause:** A syntax mistake in the command. Windows expects a space between `/grant:r` and the user, with the user and permission in quotes.

**Command I was working toward:**

```cmd
icacls "C:\path\to\key.pem" /inheritance:r
icacls "C:\path\to\key.pem" /grant:r "%username%:R"
```

**Outcome:** I was still unable to get the laptop SSH connection working, so I switched to **EC2 Instance Connect** in the AWS Console, which opens a browser-based terminal and let me complete the rest of the module.

**Lesson learned:** Private keys must be readable only by their owner, and the command to enforce that differs by operating system. Exact syntax matters, and having a backup way into a server keeps you unblocked while you debug.

## Cleanup

After finishing and documenting the project, I **terminated the EC2 instance** so it would not keep running and incur charges. Cleaning up unused cloud resources is an important cost-control habit.

## Key Learnings

- Cloud access has several layers (key pair, file permissions, OS username, security group, network). A failure at any one looks similar from the outside, so check them one at a time.
- When one access method fails, a working alternative like EC2 Instance Connect keeps the project moving.
- Restricting SSH to my own IP and opening only ports 22 and 80 follows the principle of least privilege.
- `systemctl enable` makes a service start on boot, while `systemctl start` only starts it now.
- Terminate cloud resources when you are done to avoid unexpected costs.

## Conclusion

I launched and secured an Ubuntu 24.04 server on AWS, practised core Linux commands, created a user, configured security group rules, deployed Nginx, and verified it in the browser. Troubleshooting the SSH key permission issue taught me to read errors carefully and to keep a backup access method.

---

> **Security note:** Public IPs, account IDs, and key contents are hidden in the screenshots. No private keys are stored in this repository.
