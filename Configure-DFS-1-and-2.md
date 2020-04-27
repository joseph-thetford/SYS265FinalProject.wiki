* Change interface to LAN
* Via sconfig:
    * Set IP address to 172.16.1.40 and 172.16.1.41 (for dfs 1 and 2 respectively)
    * Set netmask to 255.255.255.0
    * Set gateway to 172.16.1.2
    * Set DNS to 127.0.0.1
    * Set alternate DNS to 172.16.1.13 and 172.16.1.12 (for dc 1 and 2 respectively. Dc 1 should have dc 2 as an alternate dns and vice-versa)
    * Set hostnames to dc01/02-group2

![MS1_DC1_03](https://user-images.githubusercontent.com/54678845/79147120-72531980-7d91-11ea-90ba-8e1433387d95.png)