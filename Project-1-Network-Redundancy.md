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


![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Screenshot%202023-01-31%20190248.png)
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

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/newclip.jpg.png)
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

`set nat source rule 10 source address 10.0.5.0/24`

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

`set nat source rule 10 source address 10.0.5.0/24`

`set nat source rule 10 translation address masquerade`

`commit`

`save`

`show nat source rule 10`

- Configure DNS forwarding

`set service dns forwarding listen-address 10.0.5.1`

`set service dns forwarding allow-from 10.0.5.0/24`

`set service dns forwarding system`

`set service ssh listen address 0.0.0.0`

`commit`

`save`

`show service`

- To test connectivity 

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

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/nmtui.png)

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

`set nat destination rule 20 description "SSH->WEB01 on WAN"`

`set nat destination rule 20 destination port 22`

`set nat destination rule 20 inbound-interface eth0`

`set nat destination rule 20 protocol tcp`

`set nat destination rule 20 translation address 10.0.5.100`

`set nat destination rule 20 translation port 22`

`show nat destination rule 20`

- Repeat for vyos2

- Go to web01 and ping 8.8.8.8 to test internet connectivity

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(11).png)

## Two-Factor Authentication

- On web01 refer to article https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-8 to make changes

- To install epel repository and Google Authenticator PAM module run the following command in terminal

`sudo yum search epel`

`sudo yum install epel-release`

`sudo yum install google-authenticator qrencode-libs`

`yum install google-authenticator`

`google-authenticator`

- These questiions will pop up

`Do you want authentication tokens to be time-based (y/n) y.`

`Answer yes to that and you’ll be presented with a QR code.` 

`Scan that code with the Google Authenticator app, so you can add that account to your two-factor authentication app on your mobile device.` 

`copy and save codes`

`Next you will be asked: Do you want me to update your "~/.google_authenticator" file (y/n) y`

`Then you will be asked: Do you want to disallow multiple uses of the same authentication token? This restricts you to one login about every 30s, but it increases your chances to notice or even prevent man-in-the-middle attacks (y/n) y`

`After that you will be asked: By default, a new token is generated every 30 seconds by the mobile app. In order to compensate for possible time-skew between the client and the server, we allow an extra token before and after the current time. This allows for a time skew of up to 30 seconds between authentication server and client. If you experience problems with poor time synchronization, you can increase the window from its default size of 3 permitted codes (one previous code, the current code, the next code) to 17 permitted codes (the 8 previous codes, the current code, and the 8 next codes). This will permit for a time skew of up to 4 minutes between client and server. Do you want to do so? (y/n) n`

`Finally, you will be asked: If the computer that you are logging into isn't hardened against brute-force login attempts, you can enable rate-limiting for the authentication module. By default, this limits attackers to no more than 3 login attempts every 30s. Do you want to enable rate-limiting (y/n) y`

- Configure OpenSSH to use MFA/2FA

`sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak`

`sudo nano /etc/pam.d/sshd`

-Add the following line to the end of the /etc/pam.d/sshd file

`auth      required        pam_google_authentication.so`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/unnamed%20(12).png)


`sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`

`sudo nano /etc/ssh/sshd_config`

- Change ChallengeResponseAuthentication from no to yes

- Save and exit the file

`sudo systemctl restart sshd.service`

- Go to xubuntu-lan and ssh into web01

`ssh root@10.0.5.100`

## Set up vrrp

https://docs.vyos.io/en/latest/configuration/highavailability/index.html

## Configure VRRP group on vyos1

`configure`

`set high-availability vrrp group WAN vrid 10`

`set high-availability vrrp group WAN interface eth0`

`set high-availability vrrp group WAN priority '200'`

`set high-availability vrrp group WAN address 10.0.17.104/24`


`set high-availability vrrp group LAN vrid 20`

`set high-availability vrrp group LAN interface eth1`

`set high-availability vrrp group LAN priority '200'`

`set high-availability vrrp group LAN address 10.0.5.1/24`

`show high-availability vrrp`

`commit`

`save`

## Configure VRRP group on vyos2

`configure`

`set high-availability vrrp group LAN vrid 20`

`set high-availability vrrp group LAN interface eth1`

`set high-availability vrrp group LAN priority '100'`

`set high-availability vrrp group LAN address 10.0.5.1/24`


`set high-availability vrrp group WAN vrid 10`

`set high-availability vrrp group WAN interface eth0`

`set high-availability vrrp group WAN priority '100'`

`set high-availability vrrp group WAN address 10.0.17.104/24`

`show high-availability vrrp`

`commit`

`save`

*NAT rules* See above

## Apache Installation on web01
- On web01

`sudo yum update`

`yum install httpd`

`systemctl start httpd`

`systemctl enable httpd.service`

`firewall-cmd --add-service=http --permanent`

`firewall-cmd --reload`

## Demo commands for the video

- From WAN using the arp command, determine the real firewall host behind your virtual IP

`arp -a`

- From xubuntu-lan, determine active firewall using tracepath 10.0.17.2

`tracepath -m 4 -b champain.edu`

- Active WAN and LAN firewalls should be either vyos 1 or 2.

- Kill the active firewall (it should be vyos1 or vyos2 for the active WAN/LAN connections

`(This is done manually, disconnect the network in vsphere)`

- Port forwarding should work from WAN to a virtual IP that fronts a team of vyos firewalls ->Web01
http (2 points)

`curl http://10.0.17.104`

- ssh (2 points)
with MFA (1 point)

`ssh root@10.0.17.104`

- xubuntu-lan should still be able to route to the internet (3 points)

`ping google.com`

- tracepath/traceroute from xubuntu-lan should show the first hop as the redundant firewall.

`tracepath -m 4 -b champlain.edu`


## Reflections:
- This lab caused me a lot of issues throughout different parts as I worked through it. One of the big things was I had DNS resolution issues so that I could have connectivity to set up MFA. I ultimately needed to change my DNS forwarding listening address to 10.0.5.2 from what I had it at which was 10.0.5.1 to fix the issue. I also had to set service DNS forwarding listen-address 10.0.5.1 on my vyos2 which I somehow forgot to do.
