# Preface

## <u>About</u>
This page provides instructions for configuring the front-end of CiviPress. This entails setting up Apache, WordPress, CiviCRM, Orchestrator, and ProxySQL. Each step includes an identity that indicates which application should be used for the instructions that proceed. Examples are also provided for steps that have varying parameters depending on the context (server names, usernames, passwords, etc).

Note: Even though each new step indicates shelling into the server, it is not necessary often as you can continue on a previously open terminal that is already shelled into the server. The goal is to provide ease of understanding if a specific portion needs to be configured or changed in contrast from going through start to finish.

## <u>Example Values</u>
The following values will be used for the examples:

| Parameter                  | Value                 |
|----------------------------|-----------------------|
| User on VPS servers        | luke                  |
| CiviPress Front-End Server | b14.jmaconsulting.biz |
| Primary Percona Server     | b13.jmaconsulting.biz |

<br></br>

# Prerequisites
- VPS configured
- Percona Primary-Secondary replication servers configured
- ProxySQL and Orchestrator configured
  
<br></br>

# Main Documentation

## <u>1. Install Apache</u> [[source](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04)]

*Identity: Local Machine, Terminal*

```bash
# shell into the front-end server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b14.jmaconsulting.biz
```
<br></br>
*Identity: CiviPress Front-End Server, Terminal*

```bash
# install apache
$ sudo apt update
$ sudo apt upgrade -y
$ sudo apt install apache2 -y

# verify installation
$ apache2 -version

# configure firewall
$ sudo ufw app list
$ sudo ufw allow ‘Apache’

# check ufw status and enable if inactive
$ sudo ufw status
$ ​​sudo ufw enable

# IMPORTANT: YOU MUST ALLOW SSH OR YOU CANNOT SSH INTO THE SERVER
$ sudo ufw allow ssh

# allow https
$ sudo ufw allow https

# check apache status
$ sudo systemctl status apache2
```

<br></br>
## <u>2. Percona Configuration for WordPress </u>
*Identity: Local Machine, Terminal*

```bash
# shell into the Primary Percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
```

<br></br>
*Identity: Primary Percona Server, Terminal*

```bash
# login into Percona MySQL as root user and type in MySQL root password
$ mysql -uroot -p
```

<br></br>
*Identity: Primary Percona Server, MySQL Console*

```sql
/* allows WordPress to use triggers in MySQL */
mysql> SET GLOBAL log_bin_trust_function_creators=1;
```

<br></br>
## <u>3. Create a WordPress Database and User</u>
*Identity: Primary Percona Server, MySQL Console*

```sql
/* create a WordPress Database or use the one created while configuring ProxySQL */
mysql> CREATE database wp_db;

/* create a WordPress user with permissions to the WordPress database */
mysql> CREATE USER 'wp_user'@'[civipress_front_end_host]' IDENTIFIED WITH mysql_native_password BY '[password]';
mysql> GRANT ALL PRIVILEGES ON wp_db.* TO 'wp_user'@'[civipress_front_end_host]';

/* ===== example ===== */
mysql> CREATE database wp_db;
mysql> CREATE USER 'wp_user'@'b14.jmaconsulting.biz' IDENTIFIED WITH mysql_native_password BY 'pass1234';
mysql> GRANT ALL PRIVILEGES ON wp_db.* TO 'wp_user'@'b14.jmaconsulting.biz';
```

<br></br>
## <u>4. Create a CiviCRM Database and User</u>
*Identity: Primary Percona Server, MySQL Console*

```sql
/* create a CiviCRM Database or use the one created while configuring ProxySQL */
mysql> CREATE database crm_db;

/* create a CiviCRM user with permissions to the WordPress database */
mysql> CREATE USER 'crm_user'@'[civipress_front_end_host]' IDENTIFIED WITH mysql_native_password BY '[password]';
mysql> GRANT ALL PRIVILEGES ON crm_db.* TO 'crm_user'@'[civipress_front_end_host]';

/* ===== example ===== */
mysql> CREATE database crm_db;
mysql> CREATE USER 'crm_user'@'b14.jmaconsulting.biz' IDENTIFIED WITH mysql_native_password BY 'pass1234';
mysql> GRANT ALL PRIVILEGES ON crm_db.* TO 'crm_user'@'b14.jmaconsulting.biz';
```

<br></br>
## <u>5. Configure WordPress and CiviCRM Database User in ProxySQL</u>
*Identity: Local Machine, Terminal*

```bash
# shell into the front-end server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b14.jmaconsulting.biz
```

<br></br>
*Identity: CiviPress Front-End Server, Terminal*

```bash
# login into ProxySQL as admin user using the password that you set when configuring ProxySQL
$ mysql -u admin -p -h 127.0.0.1 -P 6032
```

<br></br>
*Identity:  CiviPress Front-End Server, ProxySQL Console*

```sql
/* add WordPress and CiviCRM database user to ProxySQL */
mysql> INSERT INTO mysql_users(username,password,default_hostgroup) VALUES ('wp_user','[password]',1);
mysql> INSERT INTO mysql_users(username,password,default_hostgroup) VALUES ('crm_user','[password]',1);

/* save the users with hashed passwords */
mysql> LOAD MYSQL USERS TO RUNTIME;
mysql> SAVE MYSQL USERS FROM RUNTIME;
mysql> SAVE MYSQL USERS TO DISK;

/* configuration to make failover work */
mysql> SET mysql-set_query_lock_on_hostgroup=0;
mysql> LOAD MYSQL VARIABLES TO RUNTIME;
mysql> SAVE MYSQL VARIABLES TO DISK;

/* ===== example ===== */
mysql> INSERT INTO mysql_users(username,password,default_hostgroup) VALUES ('wp_user','pass1234',1);
mysql> INSERT INTO mysql_users(username,password,default_hostgroup) VALUES ('crm_user','pass1234',1);

mysql> LOAD MYSQL USERS TO RUNTIME;
mysql> SAVE MYSQL USERS FROM RUNTIME;
mysql> SAVE MYSQL USERS TO DISK;

mysql> SET mysql-set_query_lock_on_hostgroup=0;
mysql> LOAD MYSQL VARIABLES TO RUNTIME;
mysql> SAVE MYSQL VARIABLES TO DISK;
```

<br></br>
## <u>6. Install WordPress</u>
*Identity: Local Machine, Terminal*

```bash
# shell into server with CiviPress front-end
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b14.jmaconsulting.biz
```

<br></br>
*Identity: CiviPress Front-End Server, Terminal*
```bash
# navigate to Apache site deployment directory
$ cd /var/www/html
$ sudo mkdir civipress
$ cd civipress

# download the latest version of WordPress
$ sudo wget http://wordpress.org/latest.tar.gz

# install tar and utilize to unzip the WordPress tar package
$ sudo apt install tar -y
$ sudo tar -xvf latest.tar.gz

# clean up directory
$ sudo mv wordpress/* ./
$ sudo rmdir ./wordpress/
$ sudo rm -f latest.tar.gz
```

<br></br>
## <u>7. Connect WordPress to Primary Percona Database</u>
*Identity: Local Machine, Terminal*

```bash
# shell into server with CiviPress front-end
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b14.jmaconsulting.biz
```

<br></br>
*Identity: CiviPress Front-End Server, Terminal*
```bash
# create a wp-config.php file
$ cd /var/www/html/civipress
$ sudo cp wp-config-sample.php wp-config.php
$ sudo nano wp-config.php
```

<br></br>
*Identity: wp-config.php*
```php
# change the following variables to match the WordPress user credentials

/** The name of the database for WordPress */
define( 'DB_NAME', 'database_name_here' );

/** Database username */
define( 'DB_USER', 'username_here' );

/** Database password */
define( 'DB_PASSWORD', 'password_here' );

/** Database hostname */
define( 'DB_HOST', 'localhost' );

# ===== example =====

define( 'DB_NAME', 'wp_db' );
define( 'DB_USER', 'wp_user' );
define( 'DB_PASSWORD', 'pass1234’ );
define( 'DB_HOST', 'b13.jmaconsulting.biz' );
```

<br></br>
## <u>8. Connect WordPress to ProxySQL Database and Enable SSL on WordPress</u> [[source](https://stackoverflow.com/questions/7142632/wordpress-ssl-mysql-is-this-configuration-possible)]
*Identity: Local Machine, Terminal*

```bash
# shell into server with CiviPress front-end
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b14.jmaconsulting.biz
```


<br></br>
*Identity: CiviPress Front-End Server, Terminal*

```bash
$ cd /var/www/html/civipress
$ sudo nano wp-config.php

# Proceed with installing WordPress by accessing the site. Continue with the following steps after the installtion is complete
```

<br></br>
*Identity: Local Machine, Terminal*

```bash
# shell into server with CiviPress front-end
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b14.jmaconsulting.biz
```

<br></br>
*Identity: CiviPress Front-End Server, Terminal*
```bash
# edit wp-config.php to connect through ProxySQL
$ cd /var/www/html/civipress
$ sudo cp wp-config-sample.php wp-config.php
$ sudo nano wp-config.php
```

<br></br>
*Identity: wp-config.php*

```php
# add the following before the line: /* That's all, stop editing! Happy publishing. */
define('MYSQL_CLIENT_FLAGS', MYSQLI_CLIENT_SSL);
```

<br></br>
*Identity: wp-config.php*
```php
# change the values to point to ProxySQL after the installation is complete

/** Database hostname */
define( 'DB_HOST', 'b13.jmaconsulting.biz' );

# ===== example =====

define( 'DB_HOST', '127.0.0.1:6033' );
```

<br></br>
## <u>9. Install CiviCRM</u>
*Identity: Local Machine, Terminal*

```bash
# shell into server with CiviPress front-end
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b14.jmaconsulting.biz
```

<br></br>
*Identity: CiviPress Front-End Server, Terminal*

```bash
# navigate to the WordPress plugins folder
$ cd /var/www/html/civipress/wp-content/plugins

# download zip file for CiviCRM 5.50.2
# note the version will change depending on the latest release.
# Visit https://civicrm.org/download to find the link for the latest version
$ sudo wget https://download.civicrm.org/civicrm-5.50.2-wordpress.zip

# install unzip and utilize it to unzip the CiviCRM zip file
$ sudo apt install unzip
$ sudo unzip civicrm-5.50.2-wordpress.zip
$ sudo rm civicrm-5.50.2-wordpress.zip

# make an uploads folder
$ cd /var/www/html/civipress/wp-content
$ sudo mkdir uploads

# change ownership of uploads folder to allow CiviCRM to write the necessary files in the uploads folder
$ sudo chown www-data:www-data -R /var/www/html/civipress/wp-content/uploads
```

<br></br>
*Identity: WordPress Website, Logged in as Admin*
- Navigate to Plugins
- Activiate CiviCRM
- Use the database credentials for the Primary Percona server. Note: the host used in the example the Primary Percona server, not localhost (ProxySQL). CiviCRM will not install properly unless it is first directly linked to the actual database

<br></br>

``` bash
# example
Set the CiviCRM Database to mysql://crm_user:pass1234@b14.jmaconsulting.biz/crm_db

# finish installing and configuring civicrm
```

<br></br>
*Identity: CiviPress Front-End Server, Terminal*
```bash
# navigate to /var/www/html/civipress/wp-content/uploads/civicrm
$ cd /var/www/html/civipress/wp-content/uploads/civicrm
$ sudo nano civicrm.settings.php
```

<br></br>
*Identity: civicrm.settings.php*
```bash
# change the following line to from the Primary Percona server host to the ProxySQL host and port:
mysql://crm_user:pass1234@b14.jmaconsulting.biz/crm_db

# ===== example =====
mysql://crm_user:pass1234@127.0.0.1:6033/crm_db
```
