## CentOS (DHCP 1 and 2, Util)
* sudo useradd deployer
* sudo usermod -aG wheel deployer
* create /etc/sudoers/sys265 with the following contents:

`deployer ALL=(ALL) NOPASSWORD: ALL`

## Ubuntu (Docker)
* _sudo adduser deployer_
* _sudo usermod -aG sudoers_
* create /etc/sudoers.d/sys265 with the following contents:

`deployer ALL=(ALL) NOPASSWORD: ALL`

## Windows Server (MGMT1, DC 1 and 2)
Pull Ansible Agent from GitHub

* (On mgmt01 in Powershell) wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1

Execute Ansible Configuration Script

* Run Powershell as Administrator
* _Unblock-File.\ansible.ps1_
* _.\ansible.ps1 -Verbose_

## PFSense (FW1)
