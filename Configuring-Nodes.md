## CentOS (DHCP 1 and 2, Util)
* sudo useradd deployer
* sudo usermod -aG wheel deployer
* vi /etc/sudoers/sys265

`deployer ALL=(ALL) NOPASSWORD: ALL`

## Ubuntu (Docker)
* sudo adduser deployer
* sudo usermod -aG sudoers
* vi /etc/sudoers.d/sys265

`deployer ALL=(ALL) NOPASSWORD: ALL`

## Windows Server (MGMT1, DC 1 and 2)
Pull Ansible Agent from GitHub

* (On mgmt01 in Powershell) wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1

Execute Ansible Configuration Script

* Run Powershell as Administrator
* __Unblock-File.\ansible.ps1__
* __.\ansible.ps1 -Verbose__

## PFSense (FW1)
