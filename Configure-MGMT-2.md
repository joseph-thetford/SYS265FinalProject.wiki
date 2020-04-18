* Set Hostname to mgmt01-group2
* Set IP address to 172.16.1.151/24
    * `sudo ifconfig ens160 172.16.1.151 netmask 255.255.255.0`
* Set gateway address to 172.16.1.2
    * `sudo route add default gw 172.16.1.2 ens160`
* Set DNS server addresses to 172.16.1.12, 172.16.1.13
    * Install, start and enable resolvconf.service
        * sudo apt update
        * sudo apt install resolvconf
        * sudo systemctl start resolvconf
        * sudo systemctl enable resolvconf
    * Edit /etc/resolv.conf to reflect the following:
