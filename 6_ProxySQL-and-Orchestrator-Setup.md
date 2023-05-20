# Preface

## <u>About</u>
This page provides instructions for configuring ProxySQL and Orchestrator on the CiviPress front-end server for Primary-Secondary Percona server failover. This entails setting up ProxySQL, Orchestrator, and local Percona server for Orchestrator to use as a backend. Each step includes an identity that indicates which application should be used for the instructions that proceed. Examples are also provided for steps that have varying parameters depending on the context (server names, usernames, passwords, etc).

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
  
<br></br>

# Main Documentation
## <u>1. Install and Configure ProxySQL</u> [[source](https://www.percona.com/doc/percona-xtradb-cluster/LATEST/howtos/proxysql.html)]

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
# install Percona and configure root password
$ sudo apt install gnupg2 curl
$ wget https://repo.percona.com/apt/percona-release_latest.$(lsb_release -sc)_all.deb
$ sudo dpkg -i percona-release_latest.$(lsb_release -sc)_all.deb
$ sudo percona-release setup ps80
$ sudo apt install percona-server-server

# install ProxySQL
$ sudo apt install proxysql2
$ sudo service proxysql2 start

# login into ProxySQL as admin user
$ mysql -u admin -padmin -h 127.0.0.1 -P 6032
```

<br></br>
*Identity: CiviPress Front-End Server, ProxySQL Console*

```sql
/* change admin password */
mysql> set admin-admin_credentials="admin:[new_password];radminuser:radminpass";
mysql> LOAD ADMIN VARIABLES TO RUNTIME;
mysql> SAVE ADMIN VARIABLES FROM RUNTIME;

/* ===== example ===== */
mysql> set admin-admin_credentials="admin:pass1234;radminuser:radminpass";
mysql> LOAD ADMIN VARIABLES TO RUNTIME;
mysql> SAVE ADMIN VARIABLES FROM RUNTIME;
```

<br></br>
*Identity: CiviPress Front-End Server, ProxySQL Console*

```sql
/* insert the Primary and Secondary Percona servers into host groups on ProxySQL. Servers in host group 1 indicate servers with read and write permissions while series in host group 2 indicate servers with only read permissions */
mysql> INSERT INTO mysql_servers (hostname, hostgroup_id, port, weight) VALUES ('[primary_percona_host]', 1, 3306, 1000);
mysql> INSERT INTO mysql_servers (hostname, hostgroup_id, port, weight) VALUES ('[primary_percona_host]',2,3306,1000);
mysql> INSERT INTO mysql_servers (hostname, hostgroup_id, port, weight) VALUES ('[secondary_percona_host]',2,3306,1000);

/* check that the servers have been properly added to the host groups */
mysql> SELECT * FROM mysql_servers;

/* ===== example ===== */
mysql> INSERT INTO mysql_servers (hostname, hostgroup_id, port, weight) VALUES ('b13.jmaconsulting.biz',1,3306,1000);
mysql> INSERT INTO mysql_servers (hostname, hostgroup_id, port, weight) VALUES ('b13.jmaconsulting.biz',2,3306,1000);
mysql> INSERT INTO mysql_servers (hostname, hostgroup_id, port, weight) VALUES ('ovh13.jmaconsulting.biz',2,3306,1000);
mysql> SELECT * FROM mysql_servers;
```

<br></br>
*Identity: CiviPress Front-End Server, ProxySQL Console*

```sql
/* assign which host group represents write permissions read permissions */
mysql> INSERT INTO mysql_replication_hostgroups (writer_hostgroup, reader_hostgroup) VALUES ([write_hostgroup], [read_hostgroup]);

/* save everything to disk and runtime */
mysql> LOAD MYSQL SERVERS TO RUNTIME
mysql> SAVE MYSQL SERVERS TO DISK;

/* ===== example ===== */
/* In this example, writer is set as host group 1 while reader is set to 2 */
mysql> INSERT INTO mysql_replication_hostgroups (writer_hostgroup, reader_hostgroup) VALUES (1, 2);
mysql> LOAD MYSQL SERVERS TO RUNTIME
mysql> SAVE MYSQL SERVERS TO DISK;
```

<br></br>
## <u>2. Configure Monitor User on Primary Percona Server</u>

*Identity: Local Machine, Terminal*

```bash
# shell into server with Primary Percona server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
```

<br></br>
*Identity: Percona Primary Server, Terminal*

```bash
# login into Percona MySQL as root user and type in MySQL root password
$ mysql -uroot -p
```

<br></br>
*Identity: Percona Primary Server, MySQL Console*

```sql
/* create a user in the Primary MySQL server that will allow ProxySQL to monitor the status of the two Percona servers. Mysql_native_password needs to be used because ProxySQL does not support the newer authentication method for MySQL 8.0 yet */
mysql> CREATE USER 'proxysql'@'[ProxySQL_host]' IDENTIFIED WITH mysql_native_password by '[password]' REQUIRE SSL;
mysql> GRANT USAGE ON *.* TO 'proxysql'@'[ProxySQL_host]';

/* ===== example ===== */
mysql> CREATE USER 'proxysql'@'b14.jmaconsulting.biz' IDENTIFIED WITH mysql_native_password by 'pass1234' REQUIRE SSL;
mysql> GRANT USAGE ON *.* TO 'proxysql'@'b14.jmaconsulting.biz';
```

<br></br>
## <u>3. Set Monitor User on ProxySQL</u>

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
# login into ProxySQL as admin user with your new password
$ mysql -u admin -p -h 127.0.0.1 -P 6032
```

<br></br>
*Identity: CiviPress Front-End Server, ProxySQL Console*

```sql
/* add monitor user credentials to ProxySQL */
mysql> UPDATE global_variables SET variable_value='proxysql' WHERE variable_name='mysql-monitor_username';
mysql> UPDATE global_variables SET variable_value='[password]' WHERE variable_name='mysql-monitor_password';

/* save to runtime and disk */
mysql> LOAD MYSQL VARIABLES TO RUNTIME;
mysql> SAVE MYSQL VARIABLES TO DISK;

/* check that monitoring is working and there are no connection errors */
mysql> SELECT * FROM monitor.mysql_server_connect_log ORDER BY time_start_us DESC LIMIT 6;
mysql> SELECT * FROM monitor.mysql_server_ping_log ORDER BY time_start_us DESC LIMIT 6;

/* check that the servers are configured such that one server is in both the read and write host group (Primary) and the other server only has read permissions (Secondary) */
mysql> SELECT hostgroup_id,hostname,port,status FROM mysql_servers;

/* ===== example ===== */
mysql> UPDATE global_variables SET variable_value='proxysql' WHERE variable_name='mysql-monitor_username';
mysql> UPDATE global_variables SET variable_value='pass1234' WHERE variable_name='mysql-monitor_password';
mysql> LOAD MYSQL VARIABLES TO RUNTIME;
mysql> SAVE MYSQL VARIABLES TO DISK;
mysql> SELECT * FROM monitor.mysql_server_connect_log ORDER BY time_start_us DESC LIMIT 6;
mysql> SELECT * FROM monitor.mysql_server_ping_log ORDER BY time_start_us DESC LIMIT 6;
mysql> SELECT hostgroup_id,hostname,port,status FROM mysql_servers;
```
<br></br>
## <u>4. Install and Configure Orchestrator</u> [[source](https://github.com/openark/orchestrator/tree/master/docs)]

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
# install wget
$ sudo apt-get install wget

# install alien to allow installations with deb files: https://www.rosehosting.com/blog/how-to-install-rpm-packages-on-ubuntu/
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository universe
$ sudo apt update 
$ sudo apt install alien

# download orchestrator rpm file. Note: download will change based on the version of orchestrator
$ sudo wget https://github.com/openark/orchestrator/releases/download/v3.2.6/orchestrator-3.2.6-1.x86_64.rpm

# convert rpm file to deb file. Note: file will change depending on the version of orchestrator
$ sudo alien orchestrator-3.2.6-1.x86_64.rpm

# install orchestrator. Note: file will change depending on the rpm output
$ sudo dpkg -i orchestrator_3.2.6-2_amd64.deb
```

<br></br>
## <u>5. Install and Configure Orchestrator Client</u> [[source](https://github.com/openark/orchestrator/tree/master/docs)]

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
# download orchestrator-client rpm file. Note: download will change based on the version of orchestrator
$ sudo wget https://github.com/openark/orchestrator/releases/download/v3.2.6/orchestrator-client-3.2.6-1.x86_64.rpm

# convert rpm file to deb file. Note: file will change depending on the version of orchestrator
$ sudo alien orchestrator-client-3.2.6-1.x86_64.rpm

# install orchestrator-client. Note: file will change depending on the rpm output
$ sudo dpkg -i orchestrator-client_3.2.6-2_amd64.deb
```

<br></br>
## <u>6. Install and Configure Orchestrator CLI</u> [[source](https://github.com/openark/orchetrator/tree/master/docs)]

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
# download orchestrator-client rpm file. Note: download will change based on the version of orchestrator
$ sudo wget https://github.com/outbrain/orchestrator/releases/download/v1.5.7/orchestrator-cli-1.5.7-1.x86_64.rpm

# convert rpm file to deb file. Note: file will change depending on the version of orchestrator
$ sudo alien orchestrator-client-3.2.6-1.x86_64.rpm

# install orchestrator-client. Note: file will change depending on the rpm output
$ sudo dpkg -i orchestrator-client_3.2.6-2_amd64.deb
```

<br></br>
## <u>7. Create a Percona instance for Orchestrator Back-End</u> [[source](https://www.percona.com/doc/percona-server/8.0/installation/apt_repo.html)]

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
# log into mysql as root
$ mysql -uroot -p
```

<br></br>
*Identity: CiviPress Front-End Server, MySQL Console*

```sql
/* create a database for Orchestrator */
mysql> CREATE DATABASE orchestrator;

/* create a user for Orchestrator to access the database */
mysql> CREATE USER 'orchestrator'@'127.0.0.1' IDENTIFIED BY '[orch_backend_password]';
mysql> GRANT ALL PRIVILEGES ON `orchestrator`.* TO 'orchestrator'@'127.0.0.1';

/* ===== example ===== */
mysql> CREATE DATABASE orchestrator;
mysql> CREATE USER 'orchestrator'@'127.0.0.1' IDENTIFIED BY 'pass1234';
mysql> GRANT ALL PRIVILEGES ON `orchestrator`.* TO 'orchestrator'@'127.0.0.1';
```

<br></br>
## <u>8. Configure Orchestrator with Monitor User</u> [[source](https://github.com/openark/orchestrator/blob/master/docs/install.md)]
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
# navigate to the orchestrator folder and make a copy of the config file in /etc
$ cd /usr/local/orchestrator
$ sudo cp orchestrator-sample.conf.json /etc/orchestrator.conf.json
$ sudo nano /etc/orchestrator.conf.json
```

<br></br>
*Identity: orchestrator.conf.json*

```json
// edit the following lines to match the Orchestrator databse and user
...
"MySQLOrchestratorHost": "127.0.0.1",
"MySQLOrchestratorPort": 3306,
"MySQLOrchestratorDatabase": "orchestrator",
"MySQLOrchestratorUser": "orchestrator",
"MySQLOrchestratorPassword": "orch_backend_password",
...

// ===== example =====
...
"MySQLOrchestratorHost": "127.0.0.1",
"MySQLOrchestratorPort": 3306,
"MySQLOrchestratorDatabase": "orchestrator",
"MySQLOrchestratorUser": "orchestrator",
"MySQLOrchestratorPassword": "pass1234",
...
```

<br></br>
## <u>9. Grant Orchestrator Access to Primary-Secondary Percona Servers</u> [[source](https://github.com/openark/orchestrator/blob/master/docs/install.md)]
*Identity: Local Machine, Terminal*

```bash
# shell into Primary Percona Server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
```

<br></br>
*Identity: Primary Percona Server, Terminal*

```bash
# log into MySQL with root password
$ mysql -uroot -p
```

<br></br>
*Identity: Primary Percona Server, MySQL Console*

```sql
/* create a user for orchestrator to control the topology of the Percona servers */
mysql> CREATE USER 'orchestrator'@'[orch_host]' IDENTIFIED BY '[orch_topology_password]' REQUIRE SSL;
mysql> GRANT SUPER, PROCESS, REPLICATION SLAVE, RELOAD ON *.* TO 'orchestrator'@'[orch_host]';
mysql> GRANT SELECT ON mysql.slave_master_info TO 'orchestrator'@'[orch_host]';

/* ===== example ===== */
mysql> CREATE USER 'orchestrator'@'b14.jmaconsulting.biz' IDENTIFIED BY 'pass1234' REQUIRE SSL;
mysql> GRANT SUPER, PROCESS, REPLICATION SLAVE, RELOAD ON *.* TO 'orchestrator'@'b14.jmaconsulting.biz';
mysql> GRANT SELECT ON mysql.slave_master_info TO 'orchestrator'@'b14.jmaconsulting.biz';
```

<br></br>
## <u>10. Configure Orchestrator with Topology User</u> [[source](https://github.com/openark/orchestrator/blob/master/docs/install.md)]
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
# navigate to the orchestrator folder and make a copy of the config file in /etc
$ cd /usr/local/orchestrator
$ sudo cp orchestrator-sample.conf.json /etc/orchestrator.conf.json
$ sudo nano /etc/orchestrator.conf.json
```

<br></br>
*Identity: orchestrator.conf.json*

```json
// edit the following lines to match the Orchestrator databse and user
...
"MySQLTopologyUser": "orchestrator",
"MySQLTopologyPassword": "orch_topology_password",
...

// ===== example =====
...
"MySQLTopologyUser": "orchestrator",
"MySQLTopologyPassword": "pass1234",
...
```

<br></br>
## <u>11. Configure Automatic Failover on Orchestrator</u>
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
# navigate to the orchestrator folder and make a copy of the config file in /etc
$ cd /usr/local/orchestrator
$ sudo cp orchestrator-sample.conf.json /etc/orchestrator.conf.json
$ sudo nano /etc/orchestrator.conf.json
```

<br></br>
*Identity: orchestrator.conf.json*

```json
// edit the following lines to match the Orchestrator databse and user
...
"ReadOnly": false
...
"FailureDetectionPeriodBlockMinutes": 60
...
"RecoveryPeriodBlockSeconds": 3600
...
"RecoverMasterClusterFilters": [
    "_master_pattern_"
]
...

// ===== example =====
...
"ReadOnly": true
...
"FailureDetectionPeriodBlockMinutes": 1
...
"RecoveryPeriodBlockSeconds": 60
...
"RecoverMasterClusterFilters": ["*"]
```

<br></br>
## <u>12. Setup TLS Using Certbot</u> [[source](https://certbot.eff.org/instructions?ws=apache&os=ubuntufocal)]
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
$ sudo apt install snapd
$ sudo snap install core; sudo snap refresh core
$ sudo snap install --classic certbot
$ sudo ln -s /snap/bin/certbot /usr/bin/certbot

# get certificate for apache by following the prompts
$ sudo certbot --apache

# test auto renewal
$ sudo certbot renew --dry-run
```

<br></br>
## <u>13. Enable TLS on Orchestrator</u>

*Identity: Local Machine, Terminal*

```bash
# shell into server with CiviPress front-end
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b14.jmaconsulting.biz
```
<br></br>
*Identity: Primary Percona Server, Terminal*
```bash
# configure MySQL
$ sudo nano /etc/mysql/my.cnf
```

<br></br>
*Identity: my.cnf*
```
[mysqld]
ssl-ca=/var/lib/mysql/cacert.pem
ssl_cert=/var/lib/mysql/fullchain.pem
ssl_key=/var/lib/mysql/privkey.pem

[client]
ssl-ca=/var/lib/mysql/cacert.pem
ssl-cert=/var/lib/mysql/fullchain.pem
ssl-key=/var/lib/mysql/privkey.pem
```



<br></br>
*Identity: CiviPress Front-End Server, Terminal*

```bash
# edit orchestrator config to use SSL
$ sudo nano /etc/orchestrator.conf.json
```

<br></br>
*Identity: orchestrator.conf.json*

```json
// edit the following lines to match the certificate and private key location generated by certbot
...
"MySQLTopologySSLPrivateKeyFile": "",
"MySQLTopologySSLCertFile": "",
"MySQLTopologySSLCAFile": "",
"MySQLTopologySSLSkipVerify": true,
"MySQLTopologyUseMutualTLS": false,
...
"MySQLOrchestratorSSLPrivateKeyFile": "",
"MySQLOrchestratorSSLCertFile": "",
"MySQLOrchestratorSSLCAFile": "",
"MySQLOrchestratorSSLSkipVerify": true,
"MySQLOrchestratorUseMutualTLS": false,
...
"UseSSL": false,
"UseMutualTLS": false,
"SSLSkipVerify": false,
"SSLPrivateKeyFile": "",
"SSLCertFile": "",
...

// ===== example =====
...
"MySQLTopologySSLPrivateKeyFile": "/etc/letsencrypt/live/b14.jmaconsulting.biz/privkey.pem",
"MySQLTopologySSLCertFile": "/etc/letsencrypt/live/b14.jmaconsulting.biz/fullchain.pem",
"MySQLTopologySSLCAFile": "",
"MySQLTopologySSLSkipVerify": false,
"MySQLTopologyUseMutualTLS": false,
...
"MySQLOrchestratorSSLPrivateKeyFile": "/etc/letsencrypt/live/b14.jmaconsulting.biz/privkey.pem",
"MySQLOrchestratorSSLCertFile": "/etc/letsencrypt/live/b14.jmaconsulting.biz/fullchain.pem",
"MySQLOrchestratorSSLCAFile": "",
"MySQLOrchestratorSSLSkipVerify": false,
"MySQLOrchestratorUseMutualTLS": false,
...
"UseSSL": true,
"UseMutualTLS": false,
"SSLSkipVerify": false,
"SSLPrivateKeyFile": "/etc/letsencrypt/live/b14.jmaconsulting.biz/privkey.pem",
"SSLCertFile": "/etc/letsencrypt/live/b14.jmaconsulting.biz/fullchain.pem",
```

<br></br>
*Identity: CiviPress Front-End Server, Terminal*
```bash
# log into percona with root password
$ mysql -uroot -p
```

<br></br>

*Identity: CiviPress Front-End Server, Terminal*
```sql
/* Create user with permissions to reload SSL cert and key */
/* You will not need to do this again on the secondary server because replication will have copied it over already */
mysql> CREATE USER 'renew_tls_user'@'localhost' IDENTIFIED BY '[password]';
mysql> GRANT CONNECTION_ADMIN ON *.* TO 'renew_tls_user'@'localhost';
```

<br></br>
*Identity: CiviPress Front-End Server, Terminal*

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
*Identity: CiviPress Front-End Server, Terminal*
```bash
# create a bash script to copy over and reload tls cert and key whenever certbot renews
$ sudo nano /etc/letsencrypt/renewal-hooks/deploy/mysqld-deploy.sh
$ sudo chmod 700 /etc/letsencrypt/renewal-hooks/deploy/mysqld-deploy.sh
```

<br></br>
*Identity: mysqld-deploy.sh*

```bash
```bash
#!/bin/sh
domain=[civipress_frontend_host].jmaconsulting.biz
cert_dir=/var/lib/mysql
user=mysql.mysql
cp /etc/letsencrypt/live/$domain/privkey.pem $cert_dir/privkey.pem

openssl x509 -in /etc/letsencrypt/live/$domain/fullchain.pem > $cert_dir/fullchain.pem

wget https://curl.se/ca/cacert.pem -P /etc/letsencrypt/live/$domain/
cat /etc/letsencrypt/live/$domain/fullchain.pem >> /etc/letsencrypt/live/$domain/cacert.pem
cp /etc/letsencrypt/live/$domain/cacert.pem $cert_dir/cacert.pem

chown $user $cert_dir/*.pem
chmod 700 $cert_dir/*.pem

mysql --login-path=renew_tls_user@localhost --execute="ALTER INSTANCE RELOAD TLS" 

service orchestrator restart
```

<br></br>
## <u>14. Enable Front-End SSL on ProxySQL</u> [[source](https://proxysql.com/documentation/SSL-Support/)]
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
# login into ProxySQL as admin user using the password that you set when configuring ProxySQL
$ mysql -u admin -p -h 127.0.0.1 -P 6032
```

<br></br>
*Identity: CiviPress Front-End Server, ProxySQL Console*

```sql
/* change ProxySQL to allow SSL from front-end */
mysql> SET mysql-have_ssl=1;
mysql> LOAD MYSQL VARIABLES TO RUNTIME;
mysql> SAVE MYSQL VARIABLES TO DISK;
```

<br></br>
## <u>15. Enable Back-End SSL on ProxySQL</u> [[source](https://proxysql.com/documentation/SSL-Support/)]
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
# login into ProxySQL as admin user using the password that you set when configuring ProxySQL
$ mysql -u admin -p -h 127.0.0.1 -P 6032
```

<br></br>
*Identity: CiviPress Front-End Server, ProxySQL Console*

```sql
/* change ProxySQL to allow SSL from front-end */
mysql> UPDATE mysql_servers SET use_ssl=1 WHERE hostname=[primary_percona_host]
mysql> UPDATE mysql_servers SET use_ssl=1 WHERE hostname=[secondarypercona_host]
mysql> SELECT * FROM mysql_servers;
mysql> LOAD MYSQL SERVERS TO RUNTIME;
mysql> SAVE MYSQL SERVERS TO DISK;
mysql> SELECT * FROM global_variables WHERE variable_name LIKE 'mysql-ssl%';
mysql> SET mysql-ssl_p2s_ca="/var/lib/proxysql/cacert.pem";
mysql> SET mysql-ssl_p2s_cert="/var/lib/proxysql/fullchain.pem";
mysql> SET mysql-ssl_p2s_key="/var/lib/proxysql/privkey.pem";]
mysql> LOAD MYSQL VARIABLES TO RUNTIME;
mysql> SAVE MYSQL VARIABLES TO DISK;

/* ===== example ===== */
mysql> UPDATE mysql_servers SET use_ssl=1 WHERE hostname=b13.jmaconsulting.biz
mysql> UPDATE mysql_servers SET use_ssl=1 WHERE hostname=ovh13.jmaconsulting.biz
mysql> SELECT * FROM mysql_servers;
mysql> LOAD MYSQL SERVERS TO RUNTIME;
mysql> SAVE MYSQL VARIABLES TO DISK;
mysql> SELECT * FROM global_variables WHERE variable_name LIKE 'mysql-ssl%';
mysql> SET mysql-ssl_p2s_ca="/var/lib/proxysql/cacert.pem";
mysql> SET mysql-ssl_p2s_cert="/var/lib/proxysql/fullchain.pem";
mysql> SET mysql-ssl_p2s_key="/var/lib/proxysql/privkey.pem";
mysql> LOAD MYSQL VARIABLES TO RUNTIME;
mysql> SAVE MYSQL VARIABLES TO DISK;
```

<br></br>
*Identity: CiviPress Front-End Server, Terminal*
```bash
# restart ProxySQL for changes to take effect
$ sudo service proxysql restart
```

<br></br>
## <u>16. Autorenew SSL for ProxySQL</u>
*Identity: Local Machine, Terminal*

```bash
# shell into server with CiviPress front-end
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b14.jmaconsulting.biz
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
$ mysql_config_editor set --login-path=proxysql_user@localhost --host=127.0.0.1 --port=6032 --user=admin --password
$ service mysql restart
```


<br></br>
*Identity: CiviPress Front-End Server, Terminal*
```bash
# add the following line to the previous bash script to copy over and reload tls cert and key whenever certbot renews
$ sudo nano /etc/letsencrypt/renewal-hooks/deploy/mysqld-deploy.sh
```


<br></br>
*Identity: mysqld-deploy.sh*

```bash
#!/bin/sh
domain={{hostvars[inventory_hostname]['preseed_hostname']}}.{{hostvars[inventory_hostname]['preseed_domain']}}
cert_dir=/var/lib/mysql
user=mysql.mysql
cp /etc/letsencrypt/live/$domain/privkey.pem $cert_dir/privkey.pem

openssl x509 -in /etc/letsencrypt/live/$domain/fullchain.pem > $cert_dir/fullchain.pem

wget https://curl.se/ca/cacert.pem -P /etc/letsencrypt/live/$domain/
cat /etc/letsencrypt/live/$domain/fullchain.pem >> /etc/letsencrypt/live/$domain/cacert.pem
cp /etc/letsencrypt/live/$domain/cacert.pem $cert_dir/cacert.pem

chown $user $cert_dir/*.pem
chmod 700 $cert_dir/*.pem

mysql --login-path=renew_tls_user@localhost --execute="ALTER INSTANCE RELOAD TLS" 

proxy_cert_dir=/var/lib/proxysql
user=proxysql.proxysql
cp /etc/letsencrypt/live/$domain/privkey.pem $proxy_cert_dir/privkey.pem

openssl x509 -in /etc/letsencrypt/live/$domain/fullchain.pem > $proxy_cert_dir/fullchain.pem

cp /etc/letsencrypt/live/$domain/cacert.pem $proxy_cert_dir/cacert.pem
rm /etc/letsencrypt/live/$domain/cacert.pem

chown $user $proxy_cert_dir/*.pem
chmod 700 $proxy_cert_dir/*.pem

mysql --login-path=proxysql_user@localhost --execute="LOAD MYSQL VARIABLES TO RUNTIME" 
mysql --login-path=proxysql_user@localhost --execute="PROXYSQL RELOAD TLS" 

service orchestrator restart
```

<br></br>
## <u>17. Montioring the Replication Topology</u> [[source](https://github.com/outbrain/orchestrator/blob/master/doc/Orchestrator-Manual.md#download)]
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
# go to orchetrator director
$ cd /usr/local/orchestrator

# discover cluster
$ ./orchestrator -c discover -i [primary_percona_server] cli

# show replication topology
$ ./orchestrator -c topology -i [primary_percona_server] cli

# Note the cluster name will change when the primary server fails and the secondary is promoted as the new primary

# ===== example =====
$ cd /usr/local/orchestrator
$ ./orchestrator -c discover -i b13 cli
$ ./orchestrator -c topology -i b13 cli
```
