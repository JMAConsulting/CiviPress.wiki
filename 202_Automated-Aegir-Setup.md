# Preface

## <u>IMPORTANT</u>
The scripts may not run successfully since VPSs are configured in specific ways at JMA Consulting. For example, certain steps will cat a root password stored in a text file somewhere on the VPS since it was configured to automatically generate using another Ansible playbook. If you would like to use these scripts, you will have to take the time to make adjustments to certain lines of the playbook to suit your own VPS configuration.

## <u>About</u>
This page provides instructions for setting up and Aegir front end for bulk hosting of WordPress + CiviCRM sites connected to the CiviPress infrastructure. Each step includes an identity that indicates which application should be used for the instructions that proceed. Examples are also provided for steps that have varying parameters depending on the context (server names, usernames, passwords, etc).

Note: Even though each new step indicates shelling into the server, it is not necessary often as you can continue on a previously open terminal that is already shelled into the server. The goal is to provide ease of understanding if a specific portion needs to be configured or changed in contrast from going through start to finish.

## <u>Example Values</u>
The following values will be used for the examples:

| Parameter                  | Value                   |
|----------------------------|-------------------------|
| User on VPS servers        | luke                    |
| Primary Percona Server     | d4.jmaconsulting.biz    |
| Secondary Percona Server   | d5.jmaconsulting.biz    |
| Active Vault Server        | d1.jmaconsulting.biz    |
| Front End Server           | d6.jmaconsulting.biz    |

<br></br>

# Prerequisites
- 6 VPS's configured
  
<br></br>

# Main Documentation

Clone the repository from [here](https://lab.jmaconsulting.biz/jma/civipress/civipress/-/tree/main)
<br></br>

## <u>1. Add Aegir, ProxySQL, and Orchestrator Users in Primary Percona</u>

*Identity: Local Machine, Terminal*

```bash
# navigate to ansible script root directory
$ ansible-playbook -l [primary_percona_server] ./aegir_1.yml -i production -K

# enter the following:
# front_end_host

# Follow the prompts on the terminal after the script is finished

# ===== example ===== #
$ ansible-playbook -l d4.jmaconsulting.biz ./aegir_1.yml -i production -K

- d6.jmaconsulting.biz
```

<br></br>

## <u>2. Install ProxySQL, Orchestrator, and Aegir</u>

*Identity: Local Machine, Terminal*

```bash
# navigate to ansible script root directory
$ ansible-playbook -l [front_end_server] ./aegir_2.yml -i production -K

# enter the following:
# certbot email
# primary percona host
# seconday percona host
# primary percona host with no domain (d4, d5, etc)
# proxysql db user password located on primary percona server
# orchestrator db user password located on primary percona server
# aegir root user password located on primary percona server

# Follow the prompts on the terminal after the script is finished

# ===== example ===== #
$ ansible-playbook -l d6.jmaconsulting.biz ./aegir_2.yml -i production -K

- luke.yang@jmaconsulting.biz
- d4.jmaconsulting.biz
- d5.jmaconsulting.biz
- d4
- password
- password
- password
```

<br></br>
*Identity: Local Machine, Terminal*
```bash
# You might get an error with the ansible script. Shell into front end server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@d6.jmaconsulting.biz
```

<br></br>
*Identity: Front End Server, Terminal*
```bash
# Remove the aegir directory
$ rm -R /var/aegir

# recreate the directory and config folder
$ sudo mkdir /var/aegir
$ mkdir /var/aegir/config

# install aegir again. You will need to manually put in the aegir root db user password when prompted
$ apt-get install aegir3
```

<br></br>

## <u>3. Configure Additional Aegir Modules</u>

*Identity: Local Machine, Terminal*

```bash
# navigate to ansible script root directory
$ ansible-playbook -l [front_end_server] ./aegir_3.yml -i production -K
```

<br></br>

## <u>4. Switch Aegir to Use ProxySQL</u>

*Identity: Local Machine, Terminal*
```bash
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@d6.jmaconsulting.biz
```

<br></br>
*Identity: Front End Server, Terminal*
```bash
# run the drush command to get a one time reset password link
$ sudo su aegir -c 'drush @hm uli'

# Copy the link into the browser and reset password
# Navigate to the 'Hostmaster' tab located at the top right of the site
# Click on the database server (it should be the primary percona server)
# Click on the 'Edit' tab
# Change server hostname from the primary percona server to '127.0.0.1'
# Click on the 'Database' tab
# Click on the 'MySQL' radio button
# Change the port from 3306 to 6033
# Get the aegir root password from the primary percona server
# Type in the aegir root password
# Save
```

<br></br>

## <u>5. Make Changes to Allow ProxySQL and WordPress + CiviCRM to work</u>

*Identity: Local Machine, Terminal*
```bash
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@d6.jmaconsulting.biz
```

<br></br>
Apply the following [github changes](https://lab.jmaconsulting.biz/lukeyang/civipress_drush_patch/-/compare/51fa0e07882016f05f94e3ec493e307cec155fc9...afa7c401a2dfd703e7465daa3eca77e930c936e5?from_project_id=404) for the aegir drush commands

Apply the following [github changes](https://lab.jmaconsulting.biz/lukeyang/civipress_hosting_wordpress_patch/-/compare/2e6ebba4dc7375ca43419d11ad89e19cc9c0a5aa...cdd1ea50455fea55e0d087f7cec0c624c2ff4e42?from_project_id=406) for the hosting_wordpress module

<br></br>

## <u>6. Changing the Main Aegir Site to Connect to ProxySQL</u>

*Identity: Local Machine, Terminal*
```bash
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@d6.jmaconsulting.biz
```

<br></br>
*Identity: Front End Server, Terminal*
```bash
# get the main aegir site database credentials
$ nano /var/aegir/hostmaster-7.x-3.x/sites/[aegir_site]/drushrc.php
```

<br></br>
*Identity: Front End Server, Terminal*
```bash
# log into proxysql
$ mysql -u admin -p -h 127.0.0.1 -P 6032
```

<br></br>
*Identity: Front End Server, ProxySQL Admin Terminal*
```sql
mysql> INSERT INTO mysql_users(username,password,default_hostgroup) VALUES ('[db_user]', '[db_passwd]', 1);
mysql> LOAD MYSQL USERS TO RUNTIME;
mysql> SAVE MYSQL USERS FROM RUNTIME;
mysql> SAVE MYSQL USERS TO DISK;
```
<br></br>

*Identity: Local Machine, Terminal*
```bash
# shell into primary Percona server to change aegir site user password plugin
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@d4.jmaconsulting.biz
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# log into mysql
$ mysql -uroot -p
```

<br></br>
*Identity: Front End Server, MySQL Terminal*
```sql
mysql> DROP USER '[db_user]'@'[db_host]';
mysql> CREATE USER '[db_user]'@'[db_host]' IDENTIFIED WITH mysql_native_password BY '[db_passwd]';
mysql> GRANT ALL PRIVILEGES ON '[db_name]'.* to '[db_user]'@'[db_host]';
```

<br></br>
*Identity: Local Machine, Terminal*
```bash
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@d6.jmaconsulting.biz
```

<br></br>
*Identity: Front End Server, Terminal*
```bash
# get the main aegir site database credentials
$ nano /var/aegir/hostmaster-7.x-3.x/includes/database/mysql/database.inc
```


<br></br>
*Identity: database.inc*
```php
# comment out the following line
sql_mode .= ',NO_AUTO_CREATE_USER';
```

<br></br>
*Identity: Front End Server, Terminal*
```bash
# Change the database host and port
$ nano /var/aegir/hostmaster-7.x-3.x/sites/[aegir_site]/drushrc.php
```

<br></br>
*Identity: drushrc.php*
```bash
# Change the existing db_host and db_port values to ProxySQL
$options['db_host'] = '127.0.0.1';
$options['db_port'] = '6033';
```
<br></br>
Go to the Aegir Site GUI and run the Verify task on the Aegir site again.

<br></br>

## <u>7. Enabling Backend SSL for the Main Aegir Site</u>

*Identity: Local Machine, Terminal*
```bash
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@d6.jmaconsulting.biz
```

<br></br>
*Identity: Front End Server, Terminal*
```bash
# Add SSL certificate to Aegir Site
$ nano /var/aegir/hostmaster-7.x-3.x/sites/[aegir_site]/settings.php
```

<br></br>
*Identity: settings.php*
```php
# add the following to the end of the array stored in $databases['default']['default']

'pdo' => [
    PDO::MYSQL_ATTR_SSL_CA => dirname(__DIR__) . '/d6.jmaconsulting.biz/cacert.pem',
    PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT => false,
],
```