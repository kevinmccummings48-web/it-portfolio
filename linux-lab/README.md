# Linux Administration Lab (Ubuntu Server + VirtualBox)

A home lab practicing common help desk and junior sysadmin tasks on an Ubuntu virtual machine, managed remotely over SSH from a Windows PC.

## Environment

| Item | Detail |
|---|---|
| Hypervisor | VirtualBox |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Hostname | ubuntu-lab |
| Admin account | labadmin |
| Network | Port forwarding, `ssh -p 2222 labadmin@127.0.0.1` |
| Web server | Apache 2.4.66 |

## Skills practiced

SSH remote access, user and group management, file permissions, password resets and account locking, package installation, service troubleshooting, firewall configuration, log review, disk and memory checks.

## Setup

### 1. VM settings
![VM settings](screenshots/01-vm-settings.png)

### 2. Port forwarding
![Port forwarding](screenshots/02-port-forwarding.png)

### 3. Installer network configuration
![Installer network](screenshots/03-installer-network.png)

### 4. First login
![First login](screenshots/04-first-login.png)

### 5. SSH connection from Windows
![SSH connection](screenshots/05-ssh-connect.png)

### 6. System information
![System info](screenshots/06-system-info.png)

## Administration tasks

### 7. Users and groups
Created `jsmith` and a `helpdesk` group, then added the user to the group.
`adduser`, `groupadd`, `usermod -aG`, `id`
![Users and groups](screenshots/07-users-groups.png)

### 8. Shared folder permissions
Restricted `/srv/helpdesk` to the owner and the `helpdesk` group. New files inherit the group.
`chgrp`, `chmod 2770`, `ls -ld`
![Permissions](screenshots/08-permissions.png)

### 9. Password reset, lock and unlock
Reset a user's password, locked the account, unlocked it and checked the status.
`passwd`, `usermod -L`, `usermod -U`, `passwd -S`
![Account lock](screenshots/09-account-lock.png)

### 10. Package installation
Updated the package lists and installed Apache.
`apt update`, `apt install apache2`
![Package install](screenshots/10-package-install.png)

### 11. Service troubleshooting
Stopped Apache, confirmed the connection failed, restarted it and verified `200 OK`.
`systemctl`, `curl -I`
![Service fix](screenshots/11-service-fix.png)

### 12. Firewall
Enabled UFW, denying incoming traffic except SSH (22) and HTTP (80).
`ufw allow`, `ufw enable`, `ufw status verbose`
![Firewall](screenshots/12-firewall.png)

### 13. Logs and system health
Reviewed SSH logins and checked disk and memory use.
`journalctl`, `df -h`, `free -h`
![Logs and disk](screenshots/13-logs-disk.png)

## Problem I ran into

Pasting several commands at once caused the sudo password prompt to read the next commands as my password. I fixed it by running one command at a time and checking the output before moving on.
