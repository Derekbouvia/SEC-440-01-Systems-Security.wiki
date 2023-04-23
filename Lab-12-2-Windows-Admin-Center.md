# Lab 12-2 - Windows Admin Center

## Pre-Lab Configuration:

### AD01
- Make sure system is on your LAN Network
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC1.png)

- Before configuring Networking, use sconfig to turn updates to Manual

- Open powershell, run as admin

`sconfig`

`5`

`M`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC2.png)

- Set timezone to EST

- Still in sconfig

`sconfig`

`9`

- Select EST

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC3.png)


- Set Hostname to be AD01

- still in sconfig

`sconfig`

`2`

- make hostname AD01`

- Must restart to make changes

- IP is 10.0.5.5/24

- Go to Control Panel -> Network and Internet -> Network and Sharing Center -> Change Adapter Settings -> Ethernet0 -> Properties -> IPv4 

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC4.png)

- Install AD/DS, providing a domain of yourname.local

- Open server manager, click Manage, select Add Roles and Features

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC5.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC6.png)