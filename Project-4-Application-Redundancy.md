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

```

- Repeat above steps on u2, u3

## Galera Cluster Configuration

## Node 1 Configuration

- On u1

`sudo nano /etc/mysql/conf.d/galera.cnf`

- The cnf needs to have the following added...

``` [mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.201"
wsrep_node_name="mariadb01"

```


- Save, Close 

## Node 2 Configuration

- on u2

`sudo nano /etc/mysql/conf.d/galera.cnf`

- The cnf needs to have the following added...

``` 
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.202"
wsrep_node_name="mariadb02"
```


## Node 3 Configuration

- on u3

`sudo nano /etc/mysql/conf.d/galera.cnf`

- The cnf needs to have the following added...

``` 
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.203"
wsrep_node_name="mariadb03"

```

- save, close


## Start up the Galera Cluster

- Stop MariaDB on all nodes

on u1,u2,u3

`sudo systemctl stop mariadb`

`sudo systemctl status mariadb`

## Start up First Node

- on u1

`sudo galera_new_cluster`

`mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"`

## Start up the Second Node

- on u2

`systemctl start mariadb`

`sudo systemctl status mariadb`

`mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"`

## Start up the Third Node

- on u3

`systemctl start mariadb`

`sudo systemctl status mariadb`

`mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"`

## Verify Replication

- Create a Database and Table on the First Node

- on u1

`mysql -u root -p`

`CREATE DATABASE classdb;`

`SHOW DATABASES;`

`USE classdb;`

`CREATE TABLE students (id int, name varchar(20), surname varchar(20));`

`SHOW TABLES;`

`INSERT INTO students VALUES (1,"vyom","patel");`

`INSERT INTO students VALUES (2,"raj","shah");`

`SELECT * FROM students;`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/mariadbtable.png)

- Verify Replication on Node 2 and Node 3

- on u2

`mysql -u root -p`

`SHOW DATABASES;`

`USE classdb;`

`SELECT * FROM students;`

`INSERT INTO students VALUES (3,"nisha","sharma");`

`SELECT * FROM students;`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/u2mariadb.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/u2mariadb3.png)

- on u3

`mysql -u root -p`

`SHOW DATABASES;`

`USE classdb;`

`SHOW TABLES;`

`SELECT * FROM students;`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/u3mariadb.png)


## Set up haproxy

https://phoenixnap.com/kb/how-to-create-mariadb-user-grant-privileges#:~:text=To%20create%20a%20new%20MariaDB,to%20a%20local%20MySQL%20server.

https://severalnines.com/resources/whitepapers/mysql-load-balancing-with-haproxy/

https://bobcares.com/blog/mysql-load-balancing-with-haproxy/

https://www.digitalocean.com/community/tutorials/how-to-use-haproxy-to-set-up-mysql-load-balancing-3

## Set up haproxy user on mysql

`mysql -u root -p -e "INSERT INTO user (Host,User) values ('10.0.6.10','haproxy_check'); FLUSH PRIVILEGES;"`

`mysql -u root -p -e "GRANT ALL PRIVILEGES ON *.* TO 'haproxy_root'@'10.0.6.10' IDENTIFIED BY '<password>' WITH GRANT OPTION; FLUSH PRIVILEGES"`

- enter password

## Installing HAProxy

- on ha1 

`sudo sed -i "s/ENABLED=0/ENABLED=1/" /etc/default/haproxy`

`service haproxy`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/ha1snip.png)


`sudo apt-get install mysql-client`

`sudo nano /etc/haproxy/haproxy.cfg`

- Enter the following at the end of the haproxy.cfg file

``` 
listen mysql-cluster
bind *:3306
mode tcp
option mysql-check user haproxy_check
balance roundrobin
server mysql-1 10.0.5.201:3306 check fall 3 rise 2
server mysql-2 10.0.5.202:3306 check fall 3 rise 2
server mysql-3 10.0.5.203:3306 check fall 3 rise 2
``` 

- Save, Exit

- On u1, u2, and u3

`ss tulpn`

`cd /etc/mysql`

`ls`

`grep -H "127.0.0.1" */*`

`sudo nano mariadb.conf.d/50-server.cnf`

- change bind address to 0.0.0.0
- save and exit the file

`sudo systemctl restart mysql`

## Restart/start haproxy service

`sudo service haproxy start`

`service haproxy status`

`reboot`

## Use the mysql client to query HAProxy.

`mysql -h 0.0.0.0 -u haproxy_check -e "SHOW DATABASES`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/p41.png)

## Testing Load Balancing and Failover

- on ha1 and ha2

`mysql -h 0.0.0.0 -u haproxy_check -e "show variables like 'hostname'"`

`mysql -h 0.0.0.0 -u haproxy_check -e "show variables like 'hostname'"`

`mysql -h 0.0.0.0 -u haproxy_check -e "show variables like 'hostname'"`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/p42.png)

## mysql on web01

- Tested the command on web01

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/p43.png)

## Creating a php web app that connects to a remote mysql database
- on xubuntu-lan ssh to web01

`ssh root@10.0.5.100`

`cd /var/www/html`

- https://www.taniarascia.com/create-a-simple-database-app-connecting-to-mysql-with-php/
## Build a PHP & MySQL CRUD Database App From Scratch
### Step 1: Building the front end

### Index page and template partials

- Run the following commands

`mkdir public`

`cd public`

`sudo nano index.php`

- in index.php, enter the following (filepath: /var/www/html/public/index.php)

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta http-equiv="x-ua-compatible" content="ie=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <title>Simple Database App</title>

    <link rel="stylesheet" href="css/style.css" />
  </head>

  <body>
    <h1>Simple Database App</h1>

    <ul>
      <li>
        <a href="create.php"><strong>Create</strong></a> - add a user
      </li>
      <li>
        <a href="read.php"><strong>Read</strong></a> - find a user
      </li>
    </ul>
  </body>
</html>
```
- Navigate to ```10.0.5.100/public/index.php
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/p44.png)

- Next run the following commands

`mkdir templates`

`cd templates`

`sudo nano header.php`

- in header.php, enter the following (filepath: /var/www/html/public/templates/header.php)

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta http-equiv="x-ua-compatible" content="ie=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <title>Simple Database App</title>

    <link rel="stylesheet" href="css/style.css" />
  </head>

  <body>
    <h1>Simple Database App</h1>
  </body>
</html>
```

- Next run the following commands

`sudo nano footer.php`

- in footer.php, enter the following (filepath: /var/www/html/public/templates/footer.php)

```
</body>
</html>
```

- Next run the following commands

`cd ../`

`sudo nano index.php`

- in index.php, enter the following (filepath: /var/www/html/public/index.php)

```
<?php include "templates/header.php"; ?>

<ul>
  <li>
    <a href="create.php"><strong>Create</strong></a> - add a user
  </li>
  <li>
    <a href="read.php"><strong>Read</strong></a> - find a user
  </li>
</ul>

<?php include "templates/footer.php"; ?>

```
### Add a new user page

- Next run the following commands

`sudo nano create.php`

- in create.php, enter the following (filepath: /var/www/html/public/create.php)

```

<?php include "templates/header.php"; ?><h2>Add a user</h2>

    <form method="post">
    	<label for="firstname">First Name</label>
    	<input type="text" name="firstname" id="firstname">
    	<label for="lastname">Last Name</label>
    	<input type="text" name="lastname" id="lastname">
    	<label for="email">Email Address</label>
    	<input type="text" name="email" id="email">
    	<label for="age">Age</label>
    	<input type="text" name="age" id="age">
    	<label for="location">Location</label>
    	<input type="text" name="location" id="location">
    	<input type="submit" name="submit" value="Submit">
    </form>

    <a href="index.php">Back to home</a>

    <?php include "templates/footer.php"; ?>

```

- Next run the following commands

`mkdir css`

`cd css`

`sudo nano style.css`

- in style.css, enter the following (filepath: /var/www/html/public/css/style.css)

```
label {
  display: block;
  margin: 5px 0;
}

```

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/p45.png)

### Query users page
- Next run the following commands

`cd ../`

`sudo nano read.php`

- in read.php, enter the following (filepath: /var/www/html/public/read.php)

```

<?php include "templates/header.php"; ?>

    <h2>Find user based on location</h2>

    <form method="post">
    	<label for="location">Location</label>
    	<input type="text" id="location" name="location">
    	<input type="submit" name="submit" value="View Results">
    </form>

    <a href="index.php">Back to home</a>

    <?php include "templates/footer.php"; ?>

```

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/p46.png)

## Step 2: Initializing the database
- Next run the following commands

`cd ../../`

`mkdir data`

`cd data`

`sudo nano init.sql`

- in init.sql, enter the following (filepath: /var/www/html/data/init.sql)

```

CREATE DATABASE test1;

  use test1;

  CREATE TABLE users (
    id INT(11) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    firstname VARCHAR(30) NOT NULL,
    lastname VARCHAR(30) NOT NULL,
    email VARCHAR(50) NOT NULL,
    age INT(3),
    location VARCHAR(50),
    date TIMESTAMP
  );

```

### Using PDO to connect to a database
- Next run the following commands

`cd ../`

`sudo nano install.php`

- in install.php, enter the following (filepath: /var/www/html/install.php)

$connection = new PDO("mysql:host=$host", $username, $password, $options);

- Next run the following commands

`cd ../`

`sudo nano config.php`

- in config.php, enter the following (filepath: /var/www/html/config.php)

```

<?php

/**
  * Configuration for database connection
  *
  */

$host       = "localhost";
$username   = "root";
$password   = "";
$dbname     = "test1";
$dsn        = "mysql:host=$host;dbname=$dbname";
$options    = array(
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
              );

```

- Next run the following commands

`cd ../`

`sudo nano install.php`

- in install.php, enter the following (filepath: /var/www/html/install.php) (you may need to delete some code already in the file)

```

<?php

/**
  * Open a connection via PDO to create a
  * new database and table with structure.
  *
  */

require "config.php";

try {
  $connection = new PDO("mysql:host=$host", $username, $password, $options);
  $sql = file_get_contents("data/init.sql");
  $connection->exec($sql);

  echo "Database and table users created successfully.";
} catch(PDOException $error) {
  echo $sql . "<br>" . $error->getMessage();
}

```

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/p48.png)
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/p49.png)