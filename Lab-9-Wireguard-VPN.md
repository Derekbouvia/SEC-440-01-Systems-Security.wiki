# Lab 9 - Wireguard VPN

## Overview:
- For this first lab,  plan to research Wireguard VPN and install it on peer systems. MThe goal is to secure and hide both ssh and http session traffic between between EC2 and a LAN host 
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
