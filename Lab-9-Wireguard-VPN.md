# Lab 9 - Wireguard VPN

## Overview:
- For this first lab,  plan to research Wireguard VPN and install it on peer systems. The goal is to secure and hide both ssh and http session traffic between between EC2 and a LAN host 
- The reference architecture shown below will illustrate both a traditional connection between hosts as well as one through the Wireguard VPN. 
- This lab will illustrate how wireguard can be used to secure traffic across an untrusted network. 
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard1.png)
## Objectives 
- The AWS system will be able to: 
- access it's wireguard peer (xubuntu-lan) behind a nat network via ssh and icmp 
- access your LAN web server (or pool) via http 
- The LAN system xubuntu-lan can access HTTP on port 8080 on the AWS ubuntu peer through the Wireguard tunnel 
## Build Procedures
### Step 1: AWS Ubuntu Peer 
### Launch an Ubuntu 22.04 Free-Tier Instance
- Open the Learner Lab Amazon EC2 console from your AWS Educate Learner Lab Canvas Course - and go to Services - EC2
- From the console dashboard, choose Launch Instance.
Name your instance

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard2.png)

- Then Choose an Amazon Machine Image (AMI), select ubuntu free tier eligible
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard3.png)
- On the Choose an Instance Type page, select the t2.micro instance type
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard4.png)
- Select a key pair
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard5.png)
- Network Settings: Go with default
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard6.png)
- Choose Review and Launch the instance.
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard7.png)
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard8.png)

- Parameters:

- security group: launch-wizard-7
- vpc: vpc-06192793c69077a10
- subnet: subnet-025edfabfdb0b8e9c
- ipv4 DNS: ec2-3-83-151-237.compute-1.amazonaws.com

- Connect to AWS ubuntu using keys from xubuntu-lan

- Go to xubuntu-lan, log into google drive and download keypair, move it to desktop
- In xubuntu-lan, modify the permissions of the keypair file, then ssh into your AWS ubuntu instance using the ipv4 DNS address

`chmod 400 Desktop/SEC440KeyPair2.pem`

`ssh -i Desktop/SEC440KeyPair2.pem ubuntu@ec2-3-83-151-237.compute-1.amazonaws.com`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/1.png)

### Step 2: Wireguard VPN Installation and Configuration
### Install wireguard on both aws ubuntu-peer and xubuntu-lan
- On both aws ubuntu and xubuntu-lan, run the following commands

`sudo apt-get update`
 
`sudo apt-get install wireguard` 

### Create Key Pairs
- https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04

- Create a wireguard keypair on both aws ubuntu-peer and xubuntu-lan

- Tips:

- Use sudo -i to do as route
- Create them in the /etc/wireguard folder
- Use the wg genkey and wg pubkey commands
- On aws ubuntu peer and xubuntu-lan

`sudo -i`

`cd /etc`

`cd wireguard`

`wg genkey | sudo tee /etc/wireguard/private.key`

`sudo chmod go= /etc/wireguard/private.key`

`sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key`

### Wireguard Configuration
- https://manpages.ubuntu.com/manpages/focal/man8/wg.8.html
- https://www.wireguard.com/quickstart/
- On AWS ubuntu

`ip link add dev wg0 type wireguard`

`ip address add dev wg0 10.0.101.1/24`

`wg set wg0 private-key /etc/wireguard/private.key`

`wg set wg0 listen-port 51900`

`ip link set wg0 up`

`wg`

`ip a`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/2.png)

- On xubuntu-lan

`ip link add dev wg0 type wireguard`

`ip address add dev wg0 10.0.101.2/24`

`wg set wg0 private-key /etc/wireguard/private.key`

`wg set wg0 listen-port 51900`

`ip link set wg0 up`

`wg`

`ip a`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/3.png)

### Configure xubuntu-lan as a peer on aws-ubuntu-peer
- Add xubuntu-lan's public key to aws
- on aws paste the key in.

`wg set wg0 peer [key] allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900`

`wg`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/4.png)

### Configure aws-ubuntu-peer as a peer on xubuntu-lan
- Add aws ubuntu's public key to xubuntu-lan
- on xubuntu-lan paste the key in.

`wg set wg0 peer [key] allowed-ips 10.0.101.1/32 endpoint ec2-3-83-151-237.compute-1.amazonaws.com:51900`

`wg`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/5.png)

### Inbound Rules on AWS
- Edit the security group you assigned to your ubuntu instance

- Add Custom Inbound UDP rule to allow port 51900
- Add ICMP Inbound Rule to allow (if it doesn’t exist already)
- Go back to your AWS server, go to security group

- In the navigation pane, choose Security Groups.
- Select launch-wizard6
- Select Actions, Select Edit Inbound Rules
- Select Add rule, add the following 2 rules

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard22.png)

### Save Configurations on aws and xubuntu-lan
- On aws ubuntu and xubuntu-lan

`wg showconf wg0 | tee /etc/wireguard/wg0.conf`

- This will take the current wireguard config for wg0 and save it as a config file
- NOTE Address is not saved using showconf. Edit both wg0.conf to add Address such that wg0.conf looks like this
- To add the address to the wg0.conf file, do the following
- On aws ubuntu

`sudo nano wg0.conf`

~ Add the following line below private key

`Address = 10.0.101.1`

- On xubuntu-lan

`sudo nano wg0.conf`

~ Add the following line below private key

`Address = 10.0.101.2`

~ Add the following line below endpoint

`PersistentKeepAlive = 25`

### Starting/stopping wireguard and showing status
- on aws ubuntu and xubuntu-lan

`wg-quick up wg0`

`wg-quick down wg0`

`wg show`

- AWS ubuntu 
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/6.png)

- xubuntu-lan 
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard24.png)

### NOTE: If you stop working on the lab and come back to it later - your AWS Ubuntu server may have a new IP address.
- Simply updating the peer address in wg0.conf on xubuntu-lan will work
- “wg-quick up wg0” on both systems will re-establish the tunnel
## Connectivity Test #1
### SSH from AWS-Ubuntu to xubuntu-lan
- On aws ubuntu

`ssh champuser@10.0.101.2`

- DELIVERABLE 1:
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/7.png)

## Step 3: Configure Apache on AWS-Ubuntu
- Install and configure apache on AWS-Ubuntu and have it listen on port 8080
- Install service (called apache2)
- Once installed, create a new /var/www/html/index.html file. Can just be a text file that includes your name and SEC-440 Wireguard Lab. Make sure file is readable by everyone
- Update apache config to listen on port 8080 instead of 80 (tip /etc/apache2/ports.conf)
- Start the apache2 service and make sure you can access the page locally (e.g. with curl)
- On aws ubuntu

`apt-get install apache2`
`cd /var/www/html/`
`mv index.html index.txt`
`nano index.html`

~Add the following text

`Derek SEC-440 Wireguard`

~save and exit

`chmod 644 index.html`

`ls -l`

- Update apache config to listen on port 8080 instead of 80 (tip /etc/apache2/ports.conf)
- Start the apache2 service and make sure you can access the page locally (e.g. with curl)
- On aws-ubuntu

`cd /etc/apache2`

`sudo nano ports.conf`

~ change Listen 80 to Listen 8080

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/8.png)

- Save and exit
- Still in aws ubuntu terminal

`sudo systemctl restart apache2`

`sudo systemctl status apache2`

- In xubuntu-lan terminal, run the following command

`curl http://10.0.101.1:8080`

- DELIVERABLE 2

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard27.png)

## Step 4: AWS-Ubuntu to web via xubuntu-lan forwarding
- Configuration tips

- on aws, edit wg0.conf to include another (don’t remove the 10.0.101.2/32) allowed IP network (either 10.0.6.0/24 or 10.0.5.0/24 - depending on where the SEC-440 net web server is located)
- on xubuntu-lan and aws-ubuntu you need to create “post up” and “post down” rules in your wg0.conf
- These are iptables rules that allow the server to forward packets with Postrouting NAT (basically NAT’ing for the internal network.
- On aws-ubuntu terminal

`sudo -i`

`cd /etc/wireguard`

`sudo nano wg0.conf`

~ Edit Allowed IPs line, add ", 10.0.5.0/24" to the end`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Wireguard28.png)

- Go back into the wg0.conf file on aws, and in the interfaces section 

`sudo nano wg0.conf`

```PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE 
```
On xubuntu-lan sudo nano wg0.conf

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE 

Next, turn on forwarding on both xubuntu-wan and aws-ubuntu

`sysctl -w net.ipv4.ip_forward=1`

`sysctl -p`

## Connectivity Test #3
-From AWS-Ubuntu - curl to a web server inside the SEC-440 network

`curl http://10.0.5.100`

- DELIVERABLE3

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/12.png)




# ***IF AWS IP changes 
 - In xubuntu-lan in the aws terminal, re-ssh into aws ubuntu using the new ip address

`ssh -i Desktop/SEC440KeyPair2.pem ubuntu@"ipaddress`

- You will also need to update the peer address in wg0.conf on xubuntu-lan
- On xubuntu-lan terminal
- On xubuntu-lan

`sudo nano wg0.conf`

~ Change the following line: Endpoint = "whatever new ip is"

- on aws ubuntu and xubuntu-lan, do a wg-quick up wg0 on both systems to re-establish the tunnel

`wg-quick up wg0`

`wg-quick down wg0`

`wg show`