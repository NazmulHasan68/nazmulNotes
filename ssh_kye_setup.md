# SSH Access & Passwordless Authentication Guide

This document explains how to access a remote server using SSH and how to configure SSH key–based authentication to avoid entering a password on every login.

---

## Why Use SSH Keys?

Without SSH keys, the server will prompt for a password every time you connect.  
SSH keys provide:
- Stronger security
- Faster login
- Passwordless authentication

---

## SSH Login Syntax

```bash
ssh -p PORT USERNAME@HOST_IP
Example
bash
Copy code
ssh -p 21350 root@216.32.44.12
⚠️ Important
Run all commands below on your local machine,
NOT on the VPS or remote server.

Generate SSH Key Pair (Local Machine)
Windows
bash
Copy code
ssh-keygen -t rsa -b 4096 -f C:\Users\R\.ssh\id_rsa
Linux / macOS
bash
Copy code
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa
This creates:

Private key: id_rsa

Public key: id_rsa.pub

Copy Public Key to Remote Server
Linux / macOS (Recommended)
bash
Copy code
ssh-copy-id -p PORT -i ~/.ssh/id_rsa.pub USERNAME@HOST_IP
Example
bash
Copy code
ssh-copy-id -p 21350 -i ~/.ssh/id_rsa.pub u27653@216.32.44.12
Windows (Manual Method)
Step 1: Create .ssh Directory on Server
bash
Copy code
ssh -p PORT USERNAME@HOST_IP "mkdir -p /home/USERNAME/.ssh"
Example
bash
Copy code
ssh -p 21350 u27653@216.32.44.12 "mkdir -p /home/u27653/.ssh"
Step 2: Copy Public Key to Server
bash
Copy code
scp -P PORT SSH_PUBLIC_KEY_PATH USERNAME@HOST_IP:/home/USERNAME/.ssh/authorized_keys
Example
bash
Copy code
scp -P 21350 C:\Users\R\.ssh\id_rsa.pub u27653@216.32.44.12:/home/u27653/.ssh/authorized_keys
Set Correct Permissions (On Server)
bash
Copy code
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
Test Passwordless Login
bash
Copy code
ssh -p PORT USERNAME@HOST_IP
If configured correctly, you will be logged in without entering a password.

Optional: Disable Password Authentication (Recommended)
Edit SSH configuration:

bash
Copy code
sudo nano /etc/ssh/sshd_config
Update:

text
Copy code
PasswordAuthentication no
Restart SSH:

bash
Copy code
sudo systemctl restart ssh
