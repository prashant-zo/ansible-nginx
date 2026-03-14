# Ansible Nginx Automation

> Automate Nginx installation and configuration on remote servers using Ansible. Simple, repeatable, and DevOps-ready.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Setup Guide](#setup-guide)
  - [1. Install Ansible](#1-install-ansible)
  - [2. Configure SSH Authentication](#2-configure-ssh-authentication)
  - [3. Create Inventory](#3-create-inventory)
  - [4. Create Playbook](#4-create-playbook)
- [Usage](#usage)
- [Verification](#verification)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)

---

## Overview

This project demonstrates **configuration management** using Ansible by automating the installation and startup of Nginx on remote servers. It showcases how DevOps engineers can automate repetitive server configuration tasks across multiple machines efficiently.

**What this playbook does:**
- Connects to target servers via SSH (passwordless)
- Installs Nginx using the system package manager
- Ensures the Nginx service is running

---

## Architecture

```
┌─────────────────────┐         SSH          ┌─────────────────────┐
│  Ansible Control    │ ──────────────────►  │  Target Server      │
│  Node (Ubuntu)      │                      │  (AWS EC2)          │
│                     │                      │                     │
│  • Ansible installed│                      │  • Nginx installed  │
│  • Playbooks run    │                      │  • Service started  │
└─────────────────────┘                      └─────────────────────┘
```

---

## Prerequisites

| Requirement | Description |
|-------------|-------------|
| **Control Node** | Ubuntu Linux with Ansible |
| **Target** | Linux server (e.g., AWS EC2) |
| **SSH** | Passwordless SSH access from control → target |

---

## Quick Start

```bash
# 1. Install Ansible
sudo apt update && sudo apt install ansible -y

# 2. Configure SSH (see Setup Guide below)
ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa

# 3. Run the playbook
ansible-playbook -i inventory nginx-playbook.yaml
```

---

## Setup Guide

### 1. Install Ansible

On the control node (Ubuntu):

```bash
sudo apt update
sudo apt install ansible -y
ansible --version
```

### 2. Configure SSH Authentication

The control node must access the target server **without a password prompt**.

**Step 1:** Generate an SSH key on the control node.

```bash
ssh-keygen
```

**Step 2:** Copy your public key.

```bash
cat ~/.ssh/id_rsa.pub
```

**Step 3:** Add the public key to the target server's `~/.ssh/authorized_keys` file.

**Step 4:** Verify the connection.

```bash
ssh ubuntu@<target-private-ip>
```

If it connects without asking for a password, you're good to go.

### 3. Create Inventory

Create an `inventory` file with your target server IP(s):

```ini
[webservers]
172.31.xx.xx
```

### 4. Create Playbook

Create `nginx-playbook.yaml` with the tasks to install and start Nginx:

```yaml
---
- name: Install and start Nginx
  hosts: webservers
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started
        enabled: yes
```

---

## Usage

From the control node, run:

```bash
ansible-playbook -i inventory nginx-playbook.yaml
```

Ansible will:
1. Connect to the target server(s)
2. Install Nginx if not already installed
3. Start and enable the Nginx service

---

## Verification

Check that Nginx is running on the target machine:

```bash
sudo systemctl status nginx
```

Expected output: `active (running)`

---

## Project Structure

```
ansible-nginx-setup/
├── inventory           # Target server IPs
├── nginx-playbook.yaml # Ansible playbook
└── README.md           # This file
```

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Ansible** | Configuration management & automation |
| **Ubuntu** | Linux OS for control & target |
| **AWS EC2** | Cloud infrastructure |
| **SSH** | Secure remote access |
| **YAML** | Playbook definition |

---

**Author:** Prashant

