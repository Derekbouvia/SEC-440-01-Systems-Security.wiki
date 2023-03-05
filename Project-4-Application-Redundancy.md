## Requirements

- Your presentation layer (the website) should be redundant across web1 and web2 (you did this with an index page in week 3 on web1 and web2)
- Your application should be integrated with a remote and redundant database that can still operate with an outage of one or more of its database servers.
- Your architecture should make use of redundant addresses such that your application is not pinned to an IP address that is liable to be unavailable if the server goes down.  For instance, your remote database IP should be virtual.

# Set Up u1, u2, and u3
- On u1

- On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-derek.bouvia
Open u1 and enter the following commands

`hostnamectl set-hostname u1-derek`

`sudo nano /etc/netplan/*.yaml`
 
Make the nano file match the image below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/u1.png)
On u2

`sudo netplan apply`

On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-derek.bouvia Open u1 and enter the following commands

hostnamectl set-hostname u2-derek

sudo nano /etc/netplan/*.yaml

Make the nano file match the image below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/u2.png)

`sudo netplan apply`

On u3

On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-derek.bouvia Open u1 and enter the following commands

hostnamectl set-hostname u3-derek

sudo nano /etc/netplan/*.yaml

Make the nano file match the image below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/U3%20netplan.png)

`sudo netplan apply`

# Set up MariaDB and Configure Cluster

- https://cloudinfrastructureservices.co.uk/how-to-setup-mariadb-clustering-on-ubuntu-20-04/

## Install mysql and mariadb

- On u1

`sudo apt-get update`

`sudo apt-get install mariadb-server -y`

`sudo systemctl start mariadb`

`sudo systemctl status mariadb`

`sudo mysql_secure_installation`

``` Enter current password for root (enter for none):
Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
New password:
Re-enter new password:
Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database and access to it? [Y/n] Y
Reload privilege tables now? [Y/n] Y
