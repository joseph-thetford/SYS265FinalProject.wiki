# SYS265 Final Project
Contributors: Ben Fretz, Giang Pham, Joe Thetford

[System RVTMs](https://docs.google.com/document/d/1q4PixUPixnsDlvqeXqhSZV06mVo4DdcBp1MbVXXqW7U/edit?usp=sharing)

## Milestone 1
[Demo of Redundant ADDS](https://drive.google.com/file/d/1D1bGyBkxFFyTIVBS-22-epWJ-lqaktvz/view?usp=sharing)
### Network Connection

[[Configure Firewall]]
* Set interface 1 to WAN
* Set interface 2 to the group LAN
* Set LAN IP address to 172.16.1.2
* Set WAN IP address to 10.0.17.22
* Set WAN upstream gateway to 10.0.17.2
    Note: Do not enable DHCP, IPv6 or HTTP when making these configurations.

![FW_MS1_01](https://user-images.githubusercontent.com/54678845/79082010-94e12600-7cf0-11ea-9a97-71a42e4a5e03.png)

[[Configure DHCP 1 and 2]]
* Change Interface to LAN
* Via nmtui:
    * Set interface address to 172.16.1.10/24 and 172.16.1.11/24 (for dhcp 1 and 2 respectively)
    * Set gateway to 172.16.1.2
    * Set DNS to 172.16.1.12
    * Set alternate DNS to 8.8.8.8
    * Set Hostname to dhcp01/02-group2

![MS1_DHCP2_01](https://user-images.githubusercontent.com/54678845/79144451-fa82f000-7d8c-11ea-8ffe-4a035b0fa52e.png)

[[Configure DFS 1 and 2]]
* Change interface to LAN
* Via sconfig:
    * Set IP address to 172.16.1.12 and 172.16.1.13 (for dc 1 and 2 respectively)
    * Set netmask to 255.255.255.0
    * Set gateway to 172.16.1.2
    * Set DNS to 172.16.1.12
    * Set alternate DNS to 8.8.8.8
    * Set hostnames to dfs01/02-group2

![MS1_DFS1_01](https://user-images.githubusercontent.com/54678845/79145280-5f8b1580-7d8e-11ea-830e-20e85e865b9c.png)

[[Configure DC 1 and 2]]
* Change interface to LAN
* Via sconfig:
    * Set IP address to 172.16.1.40 and 172.16.1.41 (for dfs 1 and 2 respectively)
    * Set netmask to 255.255.255.0
    * Set gateway to 172.16.1.2
    * Set DNS to 127.0.0.1
    * Set alternate DNS to 172.16.1.13 and 172.16.1.12 (for dc 1 and 2 respectively. Dc 1 should have dc 2 as an alternate dns and vice-versa)
    * Set hostnames to dc01/02-group2

![MS1_DC1_03](https://user-images.githubusercontent.com/54678845/79147120-72531980-7d91-11ea-90ba-8e1433387d95.png)

[[Configure MGMT 1 and 2]]
* Change interface to LAN
* Set IP address to 172.16.1.14 and 172.16.1.15 (for mgmt 1 and 2 respectively)
* Set netmask to 255.255.255.0
* Set gateway to 172.16.1.2
* Set DNS to 172.16.1.12
* Set alternate DNS to 172.16.1.13

![MS1_MGMT1_05](https://user-images.githubusercontent.com/54678845/79147449-f1e0e880-7d91-11ea-84db-ffbce5955e36.png)

[[Configure W 1 and 2]]
* Change interface to LAN
* Set IP address to 172.16.1.110 and 172.16.1.111 (for w 1 and 2 respectively)
* Set netmask to 255.255.255.0
* Set gateway to 172.16.1.2
* Set DNS to 172.16.1.12
* Set alternate DNS to 172.16.1.13

![MS1_W1_03](https://user-images.githubusercontent.com/54678845/79148476-83048f00-7d93-11ea-9333-595c0328b051.png)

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

### Domain User Creation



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

## Milestone 3