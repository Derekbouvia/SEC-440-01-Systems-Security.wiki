# Web and Proxy Redundancy

## Plan of Attack

- Web02 Configuration
- Web01 and Web02 http pages w/ hostnames
- Add vyos 1, 2 on OPT Network
- Add Eth2 to both vyos 1, 2
- Adjust Port Forwarding IP to ha proxy
- ha proxy keepalived setup
- VRRP on ha proxy setup


| Hostname         | IP Address     |
| ---------------- | -------------- |
| xubuntu-wan      | 10.0.17.44/24  |
| xubuntu-lan      | 10.0.5.6/24    |
| vyos1-eth0 (wan) | 10.0.17.14/24  |
| vyos1-eth1 (lan) | 10.0.5.2/24    |
| vyos2-eth0 (wan) | 10.0.17.74/24  |
| vyos2-eth1(lan)  | 10.0.5.3/24    |
| vrrp(wan)        | 10.0.17.104/24 |
| vrrp(lan)        | 10.0.5.1/24    |
| web01(lan)       | 10.0.5.100/24  |
| web02(lan)       | 10.0.5.101/24  |


| Network Ranges | IP Address   |
| -------------- | ------------ |
| DMZ            | 10.0.4.0/24  |
| LAN            | 10.0.5.0/24  |
| OPT            | 10.0.6.0/24  |
| WAN            | 10.0.17.0/24 |

## Web02 Configuration

- Edit settings on vcenter as shown below by changing network adapter 1 to SEC440-01-LAN-derek.bouvia

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Web02_configs.png)

- Log in to Web01

- type nmtui

- Edit a connection

- Change IPV4 Configuration from automatic to Manual

- Configure Addresses to show 10.0.5.101/24

- Set Gateway and DNS servers to 10.0.5.1

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/nmtui4web02.png)

- Set system hostname for Web02 to web02-derek

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/web02_hostname.png)

- Back on command line try to ping 8.8.8.8 to test internet connectivity

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Screenshot%202023-02-03%20223208.png)

## Apache Installation on web02

on Web02 run the following commands:

`sudo yum update`

`yum install httpd`

`systemctl start httpd`

`systemctl enable httpd.service`

`firewall-cmd --add-service=http --permanent`

`firewall-cmd --reload`

## Creating webpages for web01 and web02

- Log in to web01

`cd /var/www/html`

`vi index.html`

`type i for inserting text`

`Welcome to Web01!`

`press escape and then :wq! to save and exit`

`type cat index.html to show web01 page content`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/cat_index.html.png)

- Log in to web02

`cd /var/www/html`

`vi index.html`

`type i for inserting text`

`Welcome to Web02!`

`press escape and then :wq! to save and exit`

`type cat index.html to show web02 page content`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/web02_index.html.png)

## Add vyos 1, 2 to OPT Network

- Go to vyos1 on vcenter homepage

- Right click -> edit settings

- Add new network adapter and select SEC440-01-OPT-derek.bouvia

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/OPT_new_vyos1.png)

- Go to vyos2 on vcenter homepage

- Right click -> edit settings

- Add new network adapter and select SEC440-01-OPT-derek.bouvia

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/OPT_new_vyos2.png)

## Add ha1 and ha2 to the OPT Network

- Go to ha1 on vcenter homepage

- Right click -> edit settings

- On the Network 1 adapter add SEC440-01-OPT-derek.bouvia

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/ha1.png)

- Go to ha2 on vcenter homepage

- Right click -> edit settings

- On the Network 1 adapter add SEC440-01-OPT-derek.bouvia

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/ha2.png)

## Vyos settings

- On vyos 1

# Interfaces

`show interfaces`

`configure`

`set interfaces ethernet eth2 description "To OPT"`

`set interfaces ethernet eth2 address 10.0.6.2/24`

`commit`

`save`

`show interfaces`

# NAT Rules

`configure`

`set nat source rule 20 description "NAT FROM OPT to WAN"`

`set nat source rule 20 outbound-interface eth2`

`set nat source rule source address 10.0.6.0/24`

`set nat source rule 20 translation address masquerade`

`commit`

`save`

`show nat source rule 20`

# Configuring DNS forwarding

`set service dns forwarding listen-address 10.0.6.1`

`set service dns forwarding allow-from 10.0.6.0/24`

`commit`

`save`

`show service`

- Back on command line try to ping 8.8.8.8 to test internet connectivity

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Screenshot%202023-02-04%20002712.png)

- On vyos 2

# Interfaces

`show interfaces`

`configure`

`set interfaces ethernet eth2 description "To OPT"`

`set interfaces ethernet eth2 address 10.0.6.3/24`

`commit`

`save`

`show interfaces`

# NAT Rules

`configure`

`set nat source rule 20 description "NAT FROM OPT to WAN"`

`set nat source rule 20 outbound-interface eth2`

`set nat source rule 20 source address 10.0.6.0/24`

`set nat source rule 20 translation address masquerade`

`commit`

`save`

`show nat source rule 20`

# Configuring DNS forwarding

`set service dns forwarding listen-address 10.0.6.1`

`set service dns forwarding allow-from 10.0.6.0/24`

`commit`

`save`

`show service`

- Back on command line try to ping 8.8.8.8 to test internet connectivity

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/vyos2.png)

## Configure VRRP

- Configure VRRP group on vyos1

`configure`

`set high-availability vrrp group OPT vrid 30`

`set high-availability vrrp group OPT interface eth2`

`set high-availability vrrp group OPT priority '200'`

`set high-availability vrrp group OPT address 10.0.6.1/24`

`show high-availability vrrp`

`commit`

`save`

`exit`

`show vrrp`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/show%20vrrp.png)

- Configure VRRP group on vyos2

`configure`

`set high-availability vrrp group OPT vrid 30`

`set high-availability vrrp group OPT interface eth2`

`set high-availability vrrp group OPT priority '100'`

`set high-availability vrrp group OPT address 10.0.6.1/24`

`show high-availability vrrp`

`commit`

`save`

`exit`

`show vrrp`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/show%20vrrp%20vyos%202.png)

## ha1 and ha2 hostname and IP addresses

- Go to ha1

`hostnamectl set-hostname ha1-derek`

`sudo nano /etc/netplan/*.yaml`

- Edit the vi file to match the one shown below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/netplanha1.png)

`sudo netplan apply`

- Go to ha2 set  hostname

`hostnamectl set-hostname ha2-derek`

- Now we set IP address by doing the following

`sudo vi /etc/netplan/*.yaml`

- Edit the file to match the one below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/netplanha2.png)

`sudo netplan apply`

## ha proxy keepalived setup

- https://docs.vmware.com/en/vRealize-Operations/8.10/vrops-manager-load-balancing/GUID-EC001888-776B-42D5-9843-719EF08AB940.html
https://tizutech.com/ubuntu-netplan-gateway4-has-been-deprecated/

- Go to ha1

`sudo apt install keepalived`

`net.ipv4.ip_nonlocal_bind=1`

`sysctl -p`

`/etc/keepalived/keepalived.conf`

`/etc/keepalived/keepalived.conf`

`restart`

`systemctl enable keepalived`

`service keepalived restart`

`service haproxy restart`

`ip a | grep eth0`

## ha proxy keepalived setup

- https://www.learnitguide.net/2021/11/configure-ha-cluster-using-keepalived.html

`sudo apt update`

`sudo apt install -y haproxy`

`sudo nano /etc/haproxy/haproxy.conf`

`frontend myweb`

`bind *:80`

`option tcplog`

`mode tcp`

`default_backend web-servers`

`backend web_servers`

`mode tcp`

`balance roundrobin`

`option tcp-check`

`server web01 10.0.5.100:80 check fall 3 rise 2`

`server web02 10.0.5.101:80 check fall 3 rise 2`

`systemctl restart haproxy`

`systemctl enable haproxy`

`sudo apt update`

`sudo apt install -y keepalived`

`sudo vi /etc/keepalived/keepalived.conf`

enter the following:

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Screenshot%202023-02-06%20213611.png)

- For the yellow entries sustitute accordingly:

- enp0s8 =eth 1

- BACKUP = MASTER

- 100 = 101

- 192.168.2.100 = 10.0.6.10

`systemctl restart keepalived`

`systemctl enable keepalived`

 # Adjust Port Forwarding IP to ha proxy

- Go to vyos1

`set nat destination rule 10 translation address 10.0.6.11`

- Go to vyos2 

`set nat destination rule 10 translation address 10.0.6.10`

# Demo Video Commands

- On xubuntu-wan

`curl 10.0.17.104`

`curl 10.0.17.104`



- On xubuntu-lan, open 4 new terminal windows, ssh into vyos1,vyos2,ha1 and ha2

Terminal 1

`ssh vyos@10.0.17.14`

Terminal 2

`ssh vyos@10.0.17.74`

Terminal 3

`ssh champuser@10.0.6.11`

Terminal 4

`ssh champuser@10.0.6.11`



- Bring down vyos1

Terminal 1 (vyos1)

`show vrrp`

Terminal 2 (vyos2)

`show vrrp`

Terminal 1 (vyos1)

power off

Terminal 2 (vyos2)

`show vrrp`



- On xubuntu-wan

`curl 10.0.17.104`

`curl 10.0.17.104`



- On xubuntu-lan, open a new terminal window ssh into web01, bring down ha1

`sudo root@10.0.5.100`

`sudo shutdown -h now`



- On xubuntu-wan )web01 should not be up)

`curl 10.0.17.104`

`curl 10.0.17.104`



- On xubuntu-lan ~ Terminal 3 (ha1)

`ip a`

~ Terminal 4 (ha2) 

`ip a` 

~ Terminal 3 (ha1)

`sudo shutdown -h now 

- Terminal 4 (ha2)

`ipa`

- On xubuntu-wan (web01 should not be up)

`curl 10.0.17.104` 

`curl 10.0.17.104`