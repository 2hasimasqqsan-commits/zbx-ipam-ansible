# zbx-ipam-ansible

Ansible playbook for building a Zabbix and phpIPAM test environment on Ubuntu Server.

This project is intended for infrastructure learning, automation practice, and verification of monitoring/IP address management deployment workflows.

## Overview

This Ansible project automates the basic setup of a server environment that includes:

- Common Linux server initialization
- Package installation
- Zabbix-related setup
- phpIPAM-related setup
- Web/database service preparation
- Configuration deployment using Ansible roles and variables

The goal of this repository is to make the deployment process reproducible and easier to review.

## Intended Use

This repository is mainly for:

- Ansible practice
- Infrastructure automation training
- Zabbix deployment testing
- phpIPAM deployment testing
- Proxmox VM based lab environments

It is not intended to be used as-is for production without additional security review, backup design, monitoring design, and access control hardening.

## Example Environment

Example target environment:

| Item | Example |
|---|---|
| Controller OS | Ubuntu Server |
| Target OS | Ubuntu Server 24.04 |
| Virtualization | Proxmox VE / KVM |
| Configuration Tool | Ansible |
| Monitoring | Zabbix |
| IPAM | phpIPAM |
| Web Server | Apache or Nginx |
| Database | MariaDB |

## Directory Structure

Typical structure:

```text
zbx-ipam-ansible/
├── ansible.cfg
├── inventory.ini
├── site.yml
├── group_vars/
├── roles/
└── README.md

Depending on the current development stage, some files or roles may be added or changed.

Prerequisites

On the Ansible controller:

sudo apt update
sudo apt install -y ansible sshpass git

SSH access to the target server should be prepared in advance.

Recommended:

ssh-keygen
ssh-copy-id ansible@target-host

The target user should have sudo privileges.

Basic Usage

Clone the repository:

git clone https://github.com/<your-account>/zbx-ipam-ansible.git
cd zbx-ipam-ansible

Check connectivity:

ansible all -m ping

Run syntax check:

ansible-playbook site.yml --syntax-check

Run dry-run:

ansible-playbook site.yml --check

Apply the playbook:

ansible-playbook site.yml
Notes

Before publishing this repository, make sure that the following information is not included:

Real IP addresses
Real hostnames
Passwords
API tokens
SSH private keys
Vault password files
Internal domain names
Customer or company confidential information

Use example values such as:

192.168.56.201
192.168.56.211
192.168.56.221
zbx-ipam-web01.example.local
zbx-ipam-web02.example.local
zbx-ipam-db01.example.local
example.local
CHANGE_ME

Security Considerations

For production use, additional design is required, including:

Firewall policy
Backup and restore procedures
TLS/HTTPS configuration
Database hardening
User and role separation
Zabbix authentication policy
phpIPAM authentication policy
Log retention
Monitoring of the monitoring system itself
License

This repository is for learning and verification purposes.

License information should be added if this project is published for public use.
