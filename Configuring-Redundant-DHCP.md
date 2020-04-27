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