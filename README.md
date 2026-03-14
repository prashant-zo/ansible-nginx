# Ansible Nginx Automation

This project demonstrates basic configuration management using Ansible
by automating the installation and startup of Nginx on a remote server.
Ansible is used as a configuration management tool to manage servers and
automate repetitive tasks.

In this project, an Ansible control node connects to a target server
using SSH with passwordless authentication and executes a playbook that
installs and starts the Nginx service automatically.

The environment used for this project consists of two Linux servers (AWS
EC2 instances). One server acts as the Ansible control node where
Ansible is installed, and the other server acts as the target machine
where Nginx will be installed and configured.

To begin, Ansible must be installed on the control node. On an Ubuntu
machine this can be done using the package manager.

sudo apt update sudo apt install ansible -y ansible --version

After installing Ansible, passwordless SSH authentication must be
configured so that the control node can access the target server without
prompting for a password. First generate an SSH key on the control node.

ssh-keygen

Then copy the public key.

cat \~/.ssh/id_rsa.pub

Paste this public key inside the following file on the target server.

\~/.ssh/authorized_keys

You can verify the connection by running:

ssh ubuntu@`<target-private-ip>`{=html}

If the connection works without asking for a password, the setup is
complete.

Next, create an Ansible inventory file that contains the IP address of
the target server. The inventory file tells Ansible which machines it
needs to manage.

Example inventory file:

\[webservers\] 172.31.xx.xx

Once the inventory is ready, create an Ansible playbook that will
install and start Nginx on the target server. Playbooks are written in
YAML format and define the tasks Ansible should execute.

Example playbook file: nginx-playbook.yaml

------------------------------------------------------------------------

The playbook connects to the servers listed in the inventory file,
installs the Nginx package using the system package manager, and ensures
that the Nginx service is running.

The playbook can be executed using the following command from the
control node.

ansible-playbook -i inventory nginx-playbook.yaml

After execution, Ansible will connect to the target server, install
Nginx if it is not already installed, and start the service
automatically.

You can verify that Nginx is running on the target machine using:

sudo systemctl status nginx

If successful, the Nginx service will be active and running.

This project demonstrates core Ansible concepts such as configuration
management, SSH based automation, inventory management, and playbook
execution. It shows how DevOps engineers can automate server
configuration tasks across multiple machines efficiently.

Project structure:

ansible-nginx-setup/ ├── inventory ├── nginx-playbook.yaml └── README.md

Technologies used in this project include Ansible, Linux (Ubuntu), AWS
EC2, SSH, and YAML.

Author: Prashant 

