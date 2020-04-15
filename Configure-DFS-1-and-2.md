# Configure DFS 1 and 2
* Change interface to LAN
* Via sconfig:
    * Set IP address to 172.16.1.12 and 172.16.1.13 (for dc 1 and 2 respectively)
    * Set netmask to 255.255.255.0
    * Set gateway to 172.16.1.2
    * Set DNS to 172.16.1.12
    * Set alternate DNS to 8.8.8.8
    * Set hostnames to dfs01/02-group2