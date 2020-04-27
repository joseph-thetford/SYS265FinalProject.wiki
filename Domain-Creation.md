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