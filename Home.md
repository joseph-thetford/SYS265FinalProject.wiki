# SYS265 Final Project
Contributors: Ben Fretz, Giang Pham, Joe Thetford

[System RVTMs](https://docs.google.com/document/d/1q4PixUPixnsDlvqeXqhSZV06mVo4DdcBp1MbVXXqW7U/edit?usp=sharing)

## Milestone 1
[Demo of Redundant ADDS](https://drive.google.com/file/d/1D1bGyBkxFFyTIVBS-22-epWJ-lqaktvz/view?usp=sharing)
### Network Connection

[[Configure Firewall]]

[[Configure DHCP 1 and 2]]

[[Configure DFS 1 and 2]]

[[Configure DC 1 and 2]]

[[Configure MGMT 1]]

[[Configure MGMT 2]]

[[Configure W 1 and 2]]

[[Configure Util]]

[[Configure Docker]]

### Domain Creation
On DC01 Enter the following Powershell commands:
* Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
* Install-ADDSForest -DomainName group22.local

Reboot DC01
After the reboot:

![MS1_DC1_01](https://user-images.githubusercontent.com/54678845/79082025-a4f90580-7cf0-11ea-84bb-0c388e3b37ab.png)

![MS1_DC1_02](https://user-images.githubusercontent.com/54678845/79082056-deca0c00-7cf0-11ea-8c1b-48dbe7279855.png)

On MGMT01:
* In Server Manager:
    * Navigate to Role Administration Tool
    * Install AD DS, AD LDS Tools, DHCP Server Tools, File Service Tools
    * Add DC01 as a remote management server

![MS1_MGMT1_01](https://user-images.githubusercontent.com/54678845/79082066-facdad80-7cf0-11ea-8ccb-f183896fd8a8.png)

### Joining W1 and W2 to the Domain
In Windows Powershell, enter the following commands:

![MS1_W1_01](https://user-images.githubusercontent.com/54678845/79082085-22bd1100-7cf1-11ea-9acb-1da09f6c88f3.png)

![MS1_W1_02](https://user-images.githubusercontent.com/54678845/79082096-37010e00-7cf1-11ea-8759-101b4675a096.png)

### Creating Redundant ADDS
* Use the Powershell commands that were used to connect W 1 and 2 to the domain to connect DC2 to the domain.
* Using MGMT1, add DC2 as a server for remote management in server manager
* Install ADDS on DC2 and allow it to restart as necessary
* Click the yellow flag in the top right corner of the GUI and promote DC2 to a domain controller

![MS1_MGMT1_03](https://user-images.githubusercontent.com/54678845/79082116-5b5cea80-7cf1-11ea-9f7f-f2e637de838f.png)

![MS1_MGMT1_04](https://user-images.githubusercontent.com/54678845/79082124-66177f80-7cf1-11ea-8b89-3fc18c7320b8.png)


## Milestone 2
[Milestone 2 Video](https://drive.google.com/file/d/1h8fzsSsDJOKElOOaXEfwPi7mUSUx5fSK/view?usp=sharing)
### Configuring DHCP 1 and 2 for DHCP Service
On DHCP 1:
* `sudo yum install dhcp -y`
* Edit /etc/dhcp/dhcpd.conf to reflect the following

![DHCP_conf_01](https://user-images.githubusercontent.com/54678845/79390922-93a53880-7f3e-11ea-9cf6-505a9a3d8aa0.png)

* `systemctl start dhcpd`
* `systemctl enable dhcpd`
* `firewall-cmd --add-service=dhcp --permanent`
* `firewall-cmd --reload`

Repeat this process with DHCP 2 but instead of 172.16.1.101-150, assign it a range of 172.16.1.151-200

On W 1 and 2:

* Open Powershell with administrative privilege and enter the following commands to enable IPv4 DHCP:

![MS2_DHCPconf_02](https://user-images.githubusercontent.com/54678845/79497774-42f11680-7ff6-11ea-8c59-4ba1b38a1f9f.png)

* And enter the following to retrieve DNS settings via DHCP:

![MS2_DHCPconf_03](https://user-images.githubusercontent.com/54678845/79498657-ae87b380-7ff7-11ea-8438-f0fc28e17e32.png)

### Configure Ansible Controller and Nodes

[[Configuring Ansible Nodes]]

[[Configuring Ansible Controller]]

### Join Util to the Domain
Enter the following commands on Util:

![MS2_util1](https://user-images.githubusercontent.com/54678845/79810986-87f0b200-8342-11ea-8292-06cdebc2563d.png)

## Milestone 3
### Docker
Install Docker on Docker01-group2
* _sudo apt update_
* _sudo apt install apt-transport-https ca-certificates curl software-properties-common_
* _curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -_
* _sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"_
* _sudo apt update_
* _apt-cache policy docker-ce_
* _sudo apt install docker-ce_
* _sudo systemctl status docker_ # to see if it's running
* _apt install docker-compose_

Add user to the docker group
* _sudo usermod -aG docker ${USER}_
* _su - ${USER}_
* _id-nG_

Install httpd with Docker
* _docker pull httpd_
* _mkdir httpd # in docker home directory_ 
* _cd httpd_
* _docker run -dit --name my-httpd2 -p 8080:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd:2.4_
* _ufw allow 8080/tcp_ # to allow port 8080 traffic

[[Group Policy]]