# SYS265 Final Project
Contributors: Ben Fretz, Giang Pham, Joe Thetford

## Milestone 1
### Network Connection
Configure Firewall:
* Set interface 1 to WAN
* Set interface 2 to the group LAN
* Set LAN IP address to 172.16.1.2
* Set WAN IP address to 10.0.17.22
* Set WAN upstream gateway to 10.0.17.2
    Note: Do not enable DHCP, IPv6 or HTTP when making these configurations.
Configure DHCP 1 and 2:
* Change Interface to LAN
* Via nmtui:
    * Set interface address to 172.16.1.10/24 and 172.16.1.11/24 (for dhcp 1 and 2 respectively)
    * Set gateway to 172.16.1.2
Configure DFS 1 and 2
* Change interface to LAN
* Via sconfig:
    * Set IP address to 172.16.1.12 and 172.16.1.13 (for dc 1 and 2 respectively)
    * Set netmask to 255.255.255.0
    * Set gateway to 172.16.1.2
    * Set DNS to 172.16.1.12
    * Set hostnames to dfs01/02-group2

Configure DC 1 and 2
* Change interface to LAN
* Via sconfig:
    * Set IP address to 172.16.1.40 and 172.16.1.41 (for dfs 1 and 2 respectively)
    * Set netmask to 255.255.255.0
    * Set gateway to 172.16.1.2
    * Set DNS to 172.16.1.12
    * Set hostnames to dc01/02-group2
Configure MGMT 1 and 2
* Change interface to LAN
* Set IP address to 172.16.1.14 and 172.16.1.14 (for mgmt 1 and 2 respectively)
* Set netmask to 255.255.255.0
* Set gateway to 172.16.1.2
* set DNS to 172.16.1.12

### Domain Creation
On DC01 Enter the following Powershell commands:
* Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
* Install-ADDSForest -DomainName group22.local

Reboot DC01


On MGMT01:


### Joining WS1 and WS2 to the Domain
### Creating Redundant ADDS

## Milestone 2

## Milestone 3