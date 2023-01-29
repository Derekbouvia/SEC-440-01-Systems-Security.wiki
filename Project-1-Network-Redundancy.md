# Network Redundancy
- It is not uncommon to double the amount of equipment when addressing network, service and host redundancy. You will note that you have two vyos systems (vyos1 and vyos2). There are several ways to achieve redundancy, but VRRP is typically the choice when using vyos. You will also note that you have a new version of VYOS then previously exposed to. Some of the commands have changed such as gateway configuration.

- You have at your disposal, a few IP's on the SEC440-WAN and access to that network. 

- Your very own LAN and OPT networks to do what you wish.  Consult the  [Network Assignments](https://docs.google.com/spreadsheets/u/0/d/1U-Z5782lk_AtCqzfND0rPV1MzNhMMXZSQ3lcWXZ58zY/edit) table for further details.

## References
- https://docs.vyos.io/en/latest/configuration/highavailability/index.html
- Follow the password reset instructions at: https://www.tecmint.com/reset-forgotten-root-password-in-centos-7-rhel-7/
Tip: Power on the VM in Vcenter and open the console
Leave the console tab open and go back to the Vcenter tab
Do an Actions -Power-Reset on Web01 and quickly click back to the Web01 console tab and press the ‘e’ key at the grub loader

- First things first, Network adapters need to be on correct networks, Set passwords,IPs, hostnames on WAN, Setup xubuntu WAN,
## xubuntu-wan configuration
- Click icon in top right corner
- edit settings
- Select edit wired connections 1
- Select IPv4 settings
- Click add
- Configure the following


![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Screenshot%202023-01-29%20023524.png)
- Click Save
- Open terminal
- Ping 8.8.8.8 to see if there is internet connection

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(1).png)

## xubuntu-lan configuration
- On vcenter homepage
- Click edit settings
- Change network adapter 1 to SEC440-01-LAN-derek.bouvia

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(2).png)

- Click spinning icon top right
- Edit Settings
-Edit wired connection 1
- Select IPv4 Settings
- Click add
- Configure following Settings

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(4).png)

- Click Save

## vyos1 configuration
- Go to Vcenter homepage to edit setting
- Right click vm
- Edit Settings
- Change Network adapter 2 to SEC-440-01-LAN-derek.bouvia

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(5).png)

- Log into vyos1 box

`configure`

`set system host-name vyos1-derek`

`set interfaces ethernet eth0 description "to WAN"`

`set interfaces ethernet eth0 address 10.0.17.14/24`

`set interfaces ethernet eth1 description "To LAN"`

`set interfaces ethernet eth1 address 10.0.5.2/24`

- Set default gateway and DNS server to SEC-350-Gateway Firewall (10.0.17.2), points WAN interface to the internet

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

`set system name-server 10.0.17.2`

`commit`

`save`

`show interfaces`

- NAT rules

`configure`

`set nat source rule 10 description "NAT FROM WAN to LAN"`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 10.0.17.0/24`

`set nat source rule 10 translation address masquerade`

`commit`

`save`

`show nat source rule 10`

- Configuring DNS forwarding

`set service dns forwarding listen-address 10.0.5.1`

`set service dns forwarding allow-from 10.0.5.0/24`

`set service dns forwarding system`

`set service ssh listen address 0.0.0.0`

`commit`

`save`

`show service`

- To test connecivity 

`ping google.com`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(6).png)

## vyos2 configuration

- Vcenter homepage

- Click edit settings 

-Change Network Adapter 2 to SEC-440-01-LAN-derek.bouvia

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(7).png)

- Log into vyos2 box

`configure`

`set system host-name vyos2-derek`

`set interfaces ethernet eth0 description "to WAN`

`set interfaces ethernet eth0 address 10.0.17.74/24`

`set interfaces ethernet eth1 description "To LAN"`

`set interfaces ethernet eth1 address 10.0.5.3/24`

- Set default gateway and DNS server to SEC-350-Gateway Firewall (10.0.17.2), points WAN interface to the internet

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

`set system name-server 10.0.17.2`

`commit`

`save`

`show interfaces`

- NAT rules

`configure`

`set nat source rule 10 description "NAT FROM WAN to LAN"`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 10.0.17.0/24`

`set nat source rule 10 translation address masquerade`

`commit`

`save`

`show service`

- To test connecivity 

`ping google.com`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(8).png)

## Set up Web01
- Vcenter homepage

- Edit Settings

- Change network adapter 1 to SEC-440-01-LAN-derek.bouvia


![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(9).png)

## Reset root password for Web01
- Power on Web01

- As VM starts quickly press the "e" key at the boot menu screen

- You should now see a lot of text

- Search for "rhgb quiet" and replace with "init=/bin/bash".

- save and allow for reboot and wait for bash prompt

- check status of root partition by running "mount | grep root"

- Since we need read-write permission on write partition to change the password we need to run the following command

`mount -o remount,rw /`

- rerun the command below

`mount | grep root`

- Type `passwd root` (for username)

- Enter new password twice

- Enter the following command

`touch / .autorelabel`

-Reboot using the following command

`exec /sbin/init`

- Login to see if everything is working

## Configure Web01 IP address

-Log in to web01

- Type `nmtui`

- Edit Connection

- Change IPv4 from automatic to manual

- IP address to 10.0.5.100/24

- Gateway and DNS servers to 10.0.5.2

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(10).png)

- go to main menu of nmtui

- Select system hostname

- Change hostname to web01-derek

## Set up port forwarding and http to web01

- Go to vyos1

`configure`

`show nat destination`

`set nat destination rule 10 description "HTTP->WEB01 on WAN"`

`set nat destination rule 10 destination port 80`

`set nat destination rule 10 inbound-interface eth0`

`set nat destination rule 10 protocol tcp`

`set nat destination rule 10 translation address 10.0.5.100`

`set nat destination rule 10 translation port 80`

`commit`

`save`

`show NAT destination`

- Repeat for vyos2

- Go to web01 and ping 8.8.8.8 to test internet connectivity

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(11).png)

