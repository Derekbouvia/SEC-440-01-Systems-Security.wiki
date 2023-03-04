- Find (or write) a tiered Web Application that makes use of a remote relational database (Wordpress, Django, wiki.js or similar).  Your job is to make your application's presentation and business/logic redundant.  You have been provided three new Ubuntu Server Virtual machines with which to make this happen (hooray for netplan).  Here's two sample demos.

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Week%206%2C7%20snip%201.PNG)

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

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/snip.PNG)

On u2

On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-derek.bouvia Open u1 and enter the following commands

hostnamectl set-hostname u2-derek

sudo nano /etc/netplan/*.yaml

Make the nano file match the image below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/snip%202.PNG)

On u3

On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-derek.bouvia Open u1 and enter the following commands

hostnamectl set-hostname u3-derek

sudo nano /etc/netplan/*.yaml

Make the nano file match the image below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/snip%203.PNG)

# Install mysql and mariadb

`sudo apt-get update`

`sudo apt-get install mariadb-server`

`sudo apt-get install mysql-server`

# Log into mariadb

`sudo systemctl start mariadb`

`sudo mysql -u root -p`

# Repeat on u2 and u3
Creating a database
on u1
Make a database
https://phoenixnap.com/kb/how-to-create-a-table-in-mysql
CREATE DATABASE database_1;
SHOW DATABASES;
USE database_1;
CREATE TABLE recipes(
  name VARCHAR(255),
  description TEXT,
  ingredients TEXT
);
SHOW TABLES;