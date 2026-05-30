# Ansible-Based Linux Infrastructure Automation Platform on RHEL 9

## Overview

This project automates Linux server administration using Ansible on Red Hat Enterprise Linux 9.

The platform uses a centralized Ansible control node to manage multiple Linux servers and automate user management, web server deployment, firewall configuration, security hardening, backup management, centralized backup collection, and maintenance tasks.

## Infrastructure

### Control Node

* RHEL 9
* Ansible Control Server
* Centralized Backup Repository

### Managed Nodes

* Node1 (RHEL 9)
* Node2 (RHEL 9)

## Features

### User Management

* Automated user and group creation
* Privilege escalation using become

### Apache Deployment

* Automated installation of Apache HTTP Server
* Service startup and enablement

### Website Deployment

* Automated deployment of website content

### Firewall Configuration

* Automated firewalld installation and configuration
* HTTP service access management

### Security Hardening

* Login banner configuration
* Root SSH login restriction

### Backup Management

* Automated website backup creation
* Centralized backup collection using Ansible fetch

### Maintenance Automation

* Scheduled cleanup tasks using cron
* Automatic removal of temporary files older than 7 days

## Project Structure

```text
ansible-project/
├── inventory
├── site.yml
├── roles/
│   ├── users
│   ├── apache
│   ├── website
│   ├── firewall
│   ├── security
│   ├── backup
│   ├── central_backup
│   └── maintenance
```

## Technologies Used

* Red Hat Enterprise Linux 9
* Ansible
* SSH
* Apache HTTP Server
* Firewalld
* Cron

## Deployment

Run the complete infrastructure deployment:

```bash
ansible-playbook -i inventory site.yml
```

## Key Concepts Demonstrated

* Infrastructure as Code (IaC)
* Configuration Management
* Ansible Roles
* SSH Key Authentication
* Idempotency
* Service Management
* Backup Automation
* Security Hardening
* Centralized Administration
* Scheduled Maintenance

```
```

