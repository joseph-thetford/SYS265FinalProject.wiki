## Install Ansible on the Controller
On MGMT2:
* _sudo apt add-repository ppa:ansible/ansible_
* _sudo apt-get update_
* _sudo apt-get install sshpass ansible -y_
* _sudo apt-get install python-pip python-setuptools -y_
* _sudo pip install wheel pywinrm pywinrm[kerberos]_

## Encryption
Create RSA keypair with a private key protected by a password as the deployer user on MGMT2.

* _ssh-keygen -t rsa -C "sys265"_

![MS2_RSA1](https://user-images.githubusercontent.com/54678845/79808565-32190b80-833c-11ea-972e-c6992aab22e6.png)

Copy Public Key to each Ansible node

* _ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@docker01_

![MS2_RSA2](https://user-images.githubusercontent.com/54678845/79808543-21689580-833c-11ea-91af-ff127f6c024d.png)

Set private key to only require a password every four hours

* _eval $(ssh-agent)_
* _ssh-add -t 14400_
* Enter Password

## Ansible Setup

Create Ansible Subdirectory and Inventory File
* cd /home/deployer
* mkdir -p ansible/roles
* cd ansible
* create inventory.txt with each node listed.

Confirm Ansible Connectivity using inventory.txt
* (from ansible directory) ansible all -m ping -i inventory.txt

Feed Command to all ansible hosts using inventory.txt
* ansible all -a id -i inventory.txt

Categorize hosts by OS Family in inventory.txt under Windows and Linux tags. Add Windows variables under windows:vars

![MS2_inventory](https://user-images.githubusercontent.com/54678845/79809501-a05ecd80-833e-11ea-91de-614e3ddc1053.png)