# Preface

## <u>About</u>
This page provides instructions for configuring a third (or more) Percona slave server with TDE and automatic key rotation. Each step includes an identity that indicates which application should be used for the instructions that proceed. Examples are also provided for steps that have varying parameters depending on the context (server names, usernames, passwords, etc).

Note: Even though each new step indicates shelling into the server, it is not necessary often as you can continue on a previously open terminal that is already shelled into the server. The goal is to provide ease of understanding if a specific portion needs to be configured or changed in contrast from going through start to finish.

## <u>Example Values</u>
The following values will be used for the examples:

| Parameter                  | Value                   |
|----------------------------|-------------------------|
| User on VPS servers        | luke                    |
| Primary Percona Server     | b13.jmaconsulting.biz   |
| Third Percona Server       | ovh13.jmaconsulting.biz |
| Active Vault Server        | ovh12.jmaconsulting.biz |

<br></br>

# Prerequisites
- New VPS configured
- Primary Percona server configured
  
<br></br>

# Main Documentation

## <u>1. Install Apache</u> [[source](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04)]

*Identity: Local Machine, Terminal*

```bash
# shell into the Third Percona Server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@ovh14.jmaconsulting.biz
```
<br></br>
*Identity: Third Percona Server, Terminal*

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

# allow listen on port 3000 for Orchestrator
$ sudo ufw allow 3000
$ sudo ufw allow 6033

# check apache status
$ sudo systemctl status apache2
```

<br></br>
## <u>2. Setup TLS Using Certbot</u> [[source](https://certbot.eff.org/instructions?ws=apache&os=ubuntufocal)]
*Identity: Local Machine, Terminal*

```bash
# shell into server with Third Percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@ovh14.jmaconsulting.biz
```

<br></br>
*Identity: Third Percona Server, Terminal*

```bash
$ sudo apt install snapd
$ sudo snap install core; sudo snap refresh core
$ sudo snap install --classic certbot
$ sudo ln -s /snap/bin/certbot /usr/bin/certbot

# get certificate for apache by following the prompts
$ sudo certbot --apache

# note the location of where the certificate and private key are stored
# Certificate is saved at: /etc/letsencrypt/live/b14.jmaconsulting.biz/fullchain.pem
# Key is saved at:         /etc/letsencrypt/live/b14.jmaconsulting.biz/privkey.pem

# test auto renewal
$ sudo certbot renew --dry-run
```

<br></br>
## <u>3. Install and Configure Percona</u> [[source](https://www.haproxy.com/blog/how-to-install-haproxy-on-ubuntu/)]
*Identity: Local Machine, Terminal*

```bash
# shell into Third Percona Server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@ovh14.jmaconsulting.biz
```

<br></br>
*Identity: Third Percona Server, Terminal*
```bash
# install Percona
$ sudo apt install gnupg2 curl
$ wget https://repo.percona.com/apt/percona-release_latest.$(lsb_release -sc)_all.deb
$ sudo dpkg -i percona-release_latest.$(lsb_release -sc)_all.deb
$ sudo percona-release setup ps80
$ sudo apt install percona-server-server
```

<br></br>
*Identity: Third Percona Server, Terminal*
```bash
# Make a copy of the LetsEncrypt cert and key
$ cp /etc/letsencrypt/live/[host].jmaconsulting.biz/fullchain.pem /etc/mysql
$ cp /etc/letsencrypt/live/[host].jmaconsulting.biz/privkey.pem /etc/mysql

# change ownership
$ chown mysql:mysql /etc/mysql/fullchain.pem
$ chown mysql:mysql /etc/mysql/privkey.pem
```

<br></br>
*Identity: Third Percona Server, Terminal*
```bash
# configure MySQL

# Notice that server-id=3. Each new Percona server will need a unique server-id
$ sudo nano /etc/mysql/my.cnf
```

<br></br>
*Identity: my.cnf*
```
[mysql]
# CLIENT #
port                           = 3306

[mysqld]
[mysql]
# CLIENT #
port                           = 3306

[mysqld]
# ssl_ca=/var/lib/mysql/cacert.pem
# ssl_cert=/var/lib/mysql/fullchain.pem
# ssl_key=/var/lib/mysql/mysql/privkey.pem

early-plugin-load="keyring_vault=keyring_vault.so"
loose-keyring_vault_config="/var/lib/mysql-keyring/keyring_vault.conf"
event_scheduler=OFF

server-id = 1
log-bin = mysql-bin
binlog_format = row
gtid-mode=ON
enforce-gtid-consistency=ON
log-slave-updates
skip-slave-start
read_only=1
# require_secure_transport=ON

# INNODB #
innodb_flush_method            = O_DIRECT
innodb_log_files_in_group      = 2
innodb_log_file_size           = 128M
innodb_flush_log_at_trx_commit = 1
innodb_file_per_table          = 1
innodb_buffer_pool_size        = 2G

[client]
# ssl-ca=/var/lib/mysql/cacert.pem
# ssl-cert=/var/lib/mysql/fullchain.pem
# ssl-key=/var/lib/mysql/privkey.pem
```

<br></br>
## <u>4. Get the Vault Token</u>
*Identity: Local Machine, Terminal*

```bash
# shell into Active Vault Server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@ovh12.jmaconsulting.biz
```

<br></br>
*Identity: Active Vault Server, Terminal*
```bash
# set vault address and certificate
$ sudo bash
$ export VAULT_ADDR='https://[active_vault_host].jmaconsulting.biz:8200'
$ export VAULT_CACERT="/etc/letsencrypt/live/[active_vault_host].jmaconsulting.biz/fullchain.pem"

# login to vault as root using the inital root token stored in 1Password
$ vault login

# create the token using the policy created previously when configuring Vault
$ vault token create -policy=percona_policy_1

# Copy the token value and store it somewhere
```

<br></br>
## <u>6. Configure keyring_vault Plugin with Vault Token</u>

Identity: Local Machine, Terminal*

```bash
# shell into server with Third Percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@ovh14.jmaconsulting.biz
```

<br></br>

*Identity: Primary Percona Server, Terminal*
```bash
# copy the following code into the configuration file and write the vault token generated in the previous step in the token parameter. If you still have the token used by the Primary and Secondary Percona servers, you can use that token as well.

# Note: the use of a token generated manually is only temporary to ensure that the communcation between Percona and Vault is working. When Vault Agent and AppRole is configured, this token will be replaced.

$ sudo nano /var/lib/mysql-keyring/keyring_vault.conf
```

<br></br>
*Identity: keyring_vault.conf*
```bash
vault_url=https://[active_vault_host].jmaconsulting.biz:8200
secret_mount_point=kv/dc1/master
secret_mount_point_version=AUTO
token=[percona_policy_token]
vault_ca=/var/lib/mysql/cacert.pem
```

<br></br>

## <u>7. Configure GTID Replication on Percona: Primary Server</u> [[source](https://dev.mysql.com/doc/refman/5.7/en/replication-gtids-howto.html)]

*Identity: Local Machine, Terminal*

```bash
# shell into server with Primary Percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# Shut down Primary Percona server using root password
$ mysqladmin -uroot -p shutdown

# restart Percona
$ sudo service mysql restart
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# Log into Percona with root password
$ mysql -uroot -p
```

<br></br>
*Identity: Primary Percona Server, MySQL Console*
```sql
/* Prevent primary server from writing to the databases */
mysql> SET @@GLOBAL.read_only = ON;

/* Create replication user for third Percona server*/
mysql> CREATE USER 'repl'@'[third_percona_server]' IDENTIFIED BY '[password]';
mysql> GRANT REPLICATION SLAVE ON *.* TO 'repl'@'[third_percona_server]';

/* ===== example ===== */
mysql> CREATE USER 'repl'@'ovh14.jmaconsulting.biz' IDENTIFIED BY 'pass1234';
mysql> GRANT REPLICATION SLAVE ON *.* TO 'repl'@'ovh14.jmaconsulting.biz';
```

<br></br>
## <u>8. Configure GTID Replication on Percona: Third Server</u>

*Identity: Local Machine, Terminal*

```bash
# shell into server with Third Percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@ovh14.jmaconsulting.biz
```

<br></br>
*Identity: Third Percona Server, Terminal*
```bash
# Shut down Third Percona server using root password
$ mysqladmin -uroot -p shutdown

# restart Percona
$ sudo service mysql restart
```

<br></br>
*Identity: Third Percona Server, Terminal*
```bash
# Log into Percona with root password
$ mysql -uroot -p
```

<br></br>
*Identity: Third Percona Server, MySQL Console*
```sql
/* configure secondary percona to listen to primary */
mysql> CHANGE MASTER TO MASTER_HOST='[primary_percona_host].jmaconsulting.biz', MASTER_USER='repl', MASTER_PASSWORD='[password]', MASTER_AUTO_POSITION = 1, MASTER_SSL=1;

/* ===== example ===== */
mysql> CHANGE MASTER TO MASTER_HOST='b13.jmaconsulting.biz', MASTER_USER='repl', MASTER_PASSWORD='pass1234', MASTER_AUTO_POSITION = 1, MASTER_SSL=1;

/* Notes: This command will be used whenever we need to rejoin a failed primary percona server back as a secondary percona server performing replication. See the documentation on Percona Failover for more information.
```

Quick access: [Percona Failover](https://lab.jmaconsulting.biz/jma/civipress/civipress/-/wikis/Rejoining-Failed-Percona-Server)

<br></br>
*Identity: Third Percona Server, MySQL Console*
```sql
/* start replication on the third percona server */
mysql> START SLAVE;

/* check if replication is running */
mysql> SHOW SLAVE STATUS \G;
```

<br></br>
## <u>9. Start Primary Percona Server</u>

*Identity: Local Machine, Terminal*

```bash
# shell into server with Primary Percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# log into percona with root password
$ mysql -uroot -p
```

<br></br>
*Identity: Primary Percona Server, MySQL Console*
```sql
/* Allow primary to write to the databases */
mysql> SET @@GLOBAL.read_only = OFF;
```

<br></br>
## <u>10. Configure Vault Agent on Percona Servers</u> [[source](https://www.vaultproject.io/docs/agent/autoauth/methods/approle)]
*Identity: Local Machine, Terminal*

```bash
# shell into Primary Percona Server
# Note: you will need to repeat these steps for the secondary percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
$ ssh luke@ovh13.jmaconsulting.biz
```

<br></br>
*Identity: Primary (or Secondary) Percona Server, Terminal*

```bash
# create a directory for Vault Agent
$ sudo mkdir /var/lib/vault
$ sudo mkdir /var/lib/vault_agent
$ chown vault:vault -R /var/lib/vault
$ cd vault_agent
# create a new config file and copy in the code below
$ sudo nano /var/lib/vault_agent/vault-agent-config.hcl
```

<br></br>
*Identity: vault-agent-config.hcl*

```json
pid_file = "./pidfile"

vault {
  address = "https://[host].jmaconsulting.biz:8200"
}

auto_auth {
  method {
    type      = "approle"

    config = {
      role_id_file_path = "./vault_role_id"
      secret_id_file_path = "./vault_wrapped_secret_id"
      remove_secret_id_file_after_reading = false
    }
  }

  sink {
    type = "file"
    config = {
      path = "sink_file_wrapped_1.txt"
    }
  }

  sink {
    type = "file"
    config = {
      path = "./vault_token"
    }
  }
}

cache {
  use_auto_auth_token = true
}

listener "tcp" {
  address = "[host].jmaconsulting.biz:8100"
  tls_disable = false
  tls_cert_file="/etc/letsencrypt/live/[host].jmaconsulting.biz/fullchain.pem"
  tls_key_file="/etc/letsencrypt/live/[host].jmaconsulting.biz/privkey.pem"
}
```

<br></br>
*Identity: Primary (or Secondary) Percona Server, Terminal*

```bash
$ sudo bash
$ cd /var/lib/vault/vault_agent/
$ touch pidfile
$ touch sink_file_wrapped_1.txt
$ touch vault_role_id
$ touch vault_token
$ touch vault_wrapped_secret_id
$ chown vault:vault -R /var/lib/vault/vault_agent/
$ chmod 700 vault_role_id
$ chmod 700 vault_token
$ chmod 700 vault_wrapped_secret_id

# Copy and paste the AppRole Role ID from the previous step into vault_role_id

# Copy and past AppRole Secret Id from the previous step into vault_wrapped_secret_id

# Note: the same token and secret ID can be used for both the Primary and Secondary Percona servers

# start vault agent with the config file
$ vault agent -config=/path/to/agent-config.hcl
```

Repeat step 2 for the secondary percona server, taking note of values that need to be changed.

<br></br>
## <u>11. Configure Bash Script and Cron Job</u>
*Identity: Local Machine, Terminal*

```bash
# shell into Primary Percona Server
# Note: you will need to repeat these steps for the secondary percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
$ ssh luke@ovh13.jmaconsulting.biz
```

<br></br>
*Identity: Primary (or Secondary) Percona Server, Terminal*

```bash
# navigate to vault agent directory
$ cd vault_agent

# create a bash script and copy the following code into the file
# you will need to replace the mysql password with the password you just created for the new MySQL user
$ sudo nano renew_token.sh
```

<br></br>
*Identity: renew_token.sh*

```bash
#!/bin/bash
pkill -9 vault
vault agent -config=vault-agent-config.hcl &
sleep 60
new_token="$( cat vault_token )"
sed -i "s/token=.*/token=${new_token}/" /var/lib/mysql-keyring/keyring_vault.conf
mysql -urenew_token_user -p[password] -e "UNINSTALL PLUGIN keyring_vault";
mysql -urenew_token_user -p[password] -e "INSTALL PLUGIN keyring_vault SONAME 'keyring_vault.so';"
```

<br></br>
*Identity: Primary (or Secondary) Percona Server, Terminal*

```bash
# configure cron job and add the following code to the file
$ sudo bash
$ crontab -e
```

<br></br>
*Identity: Cron Job configuration file*

```bash
# configure cron job to repeat the first day of every month
# this will generate a new vault token, inject it into the keyring_vault.conf file, and  uninstall/install keyring_vault plugin to activate the new token
0 0 1 * * cd /path/to/vault_agent/folder && /bin/bash /path/to/renew_token.sh
```


<br></br>
## <u>12. Configure SSL Reloading When Certificate and Key Renew</u> [[source](https://krisrice.io/2022-01-28-mysql-lets-encrypt/?utm_source=dbplatz)]

*Identity: Local Machine, Terminal*

```bash
# shell into Primary Percona server
# note: you will need to repeat the following steps for the secondary Percona server except the user creation step (already created through replication)
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
$ ssh luke@ovh13.jmaconsulting.biz
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# log into percona with root password
$ mysql -uroot -p
```

<br></br>

*Identity: Primary Percona Server, MySQL Console*
```sql
/* Create user with permissions to reload SSL cert and key */
/* You will not need to do this again on the secondary server because replication will have copied it over already */
mysql> CREATE USER 'renew_tls_user'@'localhost' IDENTIFIED BY '[password]';
mysql> GRANT CONNECTION_ADMIN ON *.* TO 'renew_tls_user'@'localhost';
```

<br></br>
*Identity: Primary Percona Server, Terminal*

```bash
# install mysql client
# source: https://docs.percona.com/percona-server/8.0/installation/apt_repo.html
$ sudo apt install gnupg2 curl
$ wget https://repo.percona.com/apt/percona-release_latest.$(lsb_release -sc)_all.deb
$ sudo dpkg -i percona-release_latest.$(lsb_release -sc)_all.deb
$ sudo percona-release setup ps80
$ sudo apt install percona-server-client
$ sudo apt install libperconaserverclient21-dev

# configure a renew_tls_user and enter the password when prompted
$ mysql_config_editor set --login-path=renew_tls_user@localhost --host=localhost --user=renew_tls_user --password
$ service mysql restart
```

<br></br>
*Identity: Primary Percona Server, Terminal*

```bash
# create a bash script to copy over and reload tls cert and key whenever certbot renews
$ sudo nano /etc/letsencrypt/renewal-hooks/deploy/mysqld-deploy.sh
$ sudo chmod 700 /etc/letsencrypt/renewal-hooks/deploy/mysqld-deploy.sh
```

<br></br>
*Identity: mysqld-deploy.sh*

```bash
#!/bin/sh
domain=[primary/secondary_host].jmaconsulting.biz
cert_dir=/var/lib/mysql
user=mysql.mysql
cp /etc/letsencrypt/live/$domain/privkey.pem $cert_dir/privkey.pem

openssl x509 -in /etc/letsencrypt/live/$domain/fullchain.pem > $cert_dir/fullchain.pem

wget https://curl.se/ca/cacert.pem -P /etc/letsencrypt/live/$domain/
cat /etc/letsencrypt/live/$domain/fullchain.pem >> /etc/letsencrypt/live/$domain/cacert.pem
cp /etc/letsencrypt/live/$domain/cacert.pem $cert_dir/cacert.pem
rm /etc/letsencrypt/live/$domain/cacert.pem

chown $user $cert_dir/*.pem
chmod 700 $cert_dir/*.pem

mysql --login-path=renew_tls_user@localhost --execute="ALTER INSTANCE RELOAD TLS" 
```

<br></br>
*Identity: Primary Percona Server, Terminal*

```bash
# run bash script once to load the cert and key
$ suso bash /etc/letsencrypt/renewal-hooks/deploy/mysqld-deploy.sh
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# configure MySQL to use ssl
$ sudo nano /etc/mysql/my.cnf
```

<br></br>
*Identity: my.cnf*
```
[mysql]
# CLIENT #
port                           = 3306

[mysqld]
ssl_ca=/var/lib/mysql/cacert.pem
ssl_cert=/var/lib/mysql/fullchain.pem
ssl_key=/var/lib/mysql/mysql/privkey.pem

early-plugin-load="keyring_vault=keyring_vault.so"
loose-keyring_vault_config="/var/lib/mysql-keyring/keyring_vault.conf"
event_scheduler=OFF

server-id = 1
log-bin = mysql-bin
binlog_format = row
gtid-mode=ON
enforce-gtid-consistency=ON
log-slave-updates
skip-slave-start
read_only=1
# require_secure_transport=ON

# INNODB #
innodb_flush_method            = O_DIRECT
innodb_log_files_in_group      = 2
innodb_log_file_size           = 128M
innodb_flush_log_at_trx_commit = 1
innodb_file_per_table          = 1
innodb_buffer_pool_size        = 2G

[client]
ssl-ca=/var/lib/mysql/cacert.pem
ssl-cert=/var/lib/mysql/fullchain.pem
ssl-key=/var/lib/mysql/privkey.pem
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# restart percona
$ sudo service mysql restart
```

<br></br>
## <u>13. Configure Automatic TDE Key Rotation</u>

*Identity: Local Machine, Terminal*

```bash
# shell into server with Primary Percona server
# note: you will need to repeat the following steps for the secondary Percona server except the user creation step (already created through replication)
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
$ ssh luke@ovh13.jmaconsulting.biz
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# log into percona with root password
$ mysql -uroot -p
```

<br></br>

*Identity: Primary Percona Server, MySQL Console*
```sql
/* Create user (or just grant if the user is already created) that has permissions to rotate the master encrpytion key */
/* You will not need to do this again on the secondary server because replication will have copied it over already */
mysql> CREATE USER 'rotate_key_user'@'localhost' IDENTIFIED BY '[password]';
mysql> GRANT ENCRYPTION_KEY_ADMIN ON *.* TO 'rotate_key_user'@'localhost';
```

<br></br>
*Identity: Primary Percona Server, Terminal*

```bash
# install mysql client if not already installed
# source: https://docs.percona.com/percona-server/8.0/installation/apt_repo.html
$ sudo apt install gnupg2 curl
$ wget https://repo.percona.com/apt/percona-release_latest.$(lsb_release -sc)_all.deb
$ sudo dpkg -i percona-release_latest.$(lsb_release -sc)_all.deb
$ sudo percona-release setup ps80
$ sudo apt install percona-server-client
$ sudo apt install libperconaserverclient21-dev

# configure a renew_tls_user and enter the password when prompted
$ mysql_config_editor set --login-path=rotate_key_user@localhost --host=localhost --user=rotate_key_user --password
$ service mysql restart
```
<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
$ sudo bash
# create bash script to update 
$ nano /etc/mysql/rotate_master_key.sh
```

<br></br>
*Identity: rotate_master_key.sh*
```bash
#!/bin/bash
mysql --login-path=rotate_key_user@localhost --execute="ALTER INSTANCE ROTATE INNODB MASTER KEY;"
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# remove read permissions for all users except root
$ chmod 700 /etc/mysql/rotate_master_key.sh
$ chown root:root /etc/mysql/rotate_master_key.sh

# add script to cron
$ sudo bash
$ crontab -e
```

<br></br>
*Identity: Cron Job configuration file*
```bash
# add the following to configure cron job to repeat every 5 minutes
# this will reload the ssl certificate and private key without restarting percona
*/5 * * * * cd /etc/mysql && /bin/bash /etc/mysql/rotate_master_key.sh
```
<br></br>

## <u>14. Install and Configure Percona XtraBackup</u> [[source](https://docs.percona.com/percona-xtrabackup/latest/installation/apt_repo.html#apt-repo)]
*Identity: Local Machine, Terminal*

```bash
# shell into Active Percona Server
# Note: you will need to repeat the following steps on the Secondary Percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
$ ssh luke@ovh13.jmaconsulting.biz
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# install Percona
$ sudo apt install gnupg2 curl
$ wget https://repo.percona.com/apt/percona-release_latest.$(lsb_release -sc)_all.deb
$ sudo dpkg -i percona-release_latest.$(lsb_release -sc)_all.deb
$ percona-release enable-only tools release
$ sudo apt install percona-xtrabackup-80
$ sudo apt install qpress

# create backup directory
$ sudo mkdir /data
$ sudo mkdir /data/backups
$ sudo mkdir /data/backups/mysql
$ sudo chown -R mysql:mysql /data
$ sudo chmod -R 700 /data
```

<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# add the following to the configuration file
$ sudo nano /etc/mysql/my.cnf
```

<br></br>
*Identity: my.cnf*
```
[xtrabackup]
target_dir = /data/backups/mysql/
```
