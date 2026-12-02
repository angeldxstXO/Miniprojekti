
# Hardening as Code with Ansible

## Project Overview

This mini project demonstrates security hardening using Ansible on Debian 13.
The main objective is to automate server configuration and security management.

## Project Results
 
- Automated security hardening.  
- SSH-based remote administration.  
- Firewall management with UFW.  
- SSH security configuration.  
- Fail2ban installation and service management.  
- Automated security update configuration. 

## Project Architecture

The environment consists of two Debian 13 virtual machines running in VirtualBox.

| Component | Ansible Controller | TestServer |
|---|---|---|
| Operating System | Debian 13 | Debian 13 |
| IP Address | 192.168.50.10/24 | 192.168.50.20/24 |
| Username | controller@debian | debian@testserver |

### Architecture

```text
+-----------------------------+
|     Ansible Controller      |
|                             |
|       Debian 13             |
|       192.168.50.10/24      |
|       User: controller      |
|                             |
|       Ansible               |
+--------------+--------------+
               |
               | SSH
               | Ansible
               |
               v
+-----------------------------+
|          TestServer         |
|                             |
|       Debian 13             |
|       192.168.50.20/24      |
|       User: debian          |
|                             |
|       Security Hardening    |
+-----------------------------+
```

## Implementation

````bash
git clone https://github.com/angeldxstXO/Miniprojekti.git  
````

## Technologies Used

- Debian 13 (Trixie)
- VirtualBox
- Ansible
- OpenSSH
- UFW Firewall
- Fail2ban
- unattended-upgrades

## Directory Structure

```text
HardeningAsCode/
│
├── ansible.cfg
├── inventory.ini
├── site.yml
├── .gitignore
│
├── group_vars/
│   └── all.yml
│
└── roles/
    └── hardening/
        ├── tasks/
        │   └── main.yml
        │
        └── handlers/
            └── main.yml
```

## Ansible Controller Setup

Install Ansible and required packages:

```bash
sudo apt update
sudo apt install ansible openssh-client git -y
```

Generate an SSH key:

```bash
ssh-keygen
```

Copy the public key to TestServer:

```bash
ssh-copy-id debian@192.168.50.20
```

Test SSH connectivity:

```bash
ssh debian@192.168.50.20
```

## Inventory Configuration

The managed server is defined in `inventory.ini`   

Test Ansible connectivity:

```bash
ansible testservers -m ping
```

Expected result:

```text
testserver | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

## Security Hardening

The Ansible hardening role applies the following security configurations:  

- Root login disabled.
- Password authentication disabled.
- Public key authentication enabled.

Configuration in `group_vars/all.yml`  

### Firewall

UFW is installed and enabled.

SSH access is allowed through TCP port 22.

### Fail2ban

Fail2ban is installed and enabled to help protect SSH against repeated authentication attempts.

### Automatic Security Updates

The unattended-upgrades package is installed and its service is enabled.  

## 8. Running the Ansible Playbook

Move to project directory:

```bash
cd ~/HardeningAsCode
```

Run the playbook:

```bash
ansible-playbook site.yml -K
```


## Testing and Verification

### Ansible Connectivity

```bash
ansible testservers -m ping
```

Expected result:

```text
"ping": "pong"
```

### Privilege Escalation

```bash
ansible testservers -b -K -m command -a "whoami"
```

Expected result:

```text
root
```

### SSH Root Login Verification

```bash
ansible testservers -b -K -m shell -a "sshd -T | grep '^permitrootlogin'"
```

Expected result:

```text
permitrootlogin no
```

### SSH Password Authentication Verification

```bash
ansible testservers -b -K -m shell -a "sshd -T | grep '^passwordauthentication'"
```

Expected result:

```text
passwordauthentication no
```

### SSH Public Key Authentication Verification

```bash
ansible testservers -b -K -m shell -a "sshd -T | grep '^pubkeyauthentication'"
```

Expected result:

```text
pubkeyauthentication yes
```

## Idempotency Testing

The same Ansible playbook is executed twice:

```bash
ansible-playbook site.yml -K
```

Expected result on the second execution:

```text
changed=0
failed=0
``` 
<img width="1915" height="919" alt="image" src="https://github.com/user-attachments/assets/5ca5644b-b896-4e63-b9a4-574ce9e16052" />  


## Resources
- https://resources.cloudcops.com/blogs/ansible-for-configuration-management  
- https://terokarvinen.com/ssh-public-key-login-without-password/  
- https://terokarvinen.com/passwordless-sudo/
- https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html
- https://git-scm.com/
- https://docs.github.com/en/get-started/using-git
- https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax  

