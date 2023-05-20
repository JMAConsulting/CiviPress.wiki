# Preface

## <u>About</u>
This page provides instructions for configuring backups for Percona. Each step includes an identity that indicates which application should be used for the instructions that proceed. Examples are also provided for steps that have varying parameters depending on the context (server names, usernames, passwords, etc).

Note: Even though each new step indicates shelling into the server, it is not necessary often as you can continue on a previously open terminal that is already shelled into the server. The goal is to provide ease of understanding if a specific portion needs to be configured or changed in contrast from going through start to finish.

<br></br>

## <u>Example Values</u>
The following values will be used for the examples:

| Parameter                  | Value                   |
|----------------------------|-------------------------|
| User on VPS servers        | luke                    |
| Primary Percona Server     | b13.jmaconsulting.biz   |
| Secondary Percona Server   | ovh13.jmaconsulting.biz |

<br></br>

# Prerequisites
- Percona primary secondary replication servers configured
  
<br></br>

# Main Documentation
## <u>1. Install and Configure Percona XtraBackup</u> [[source](https://docs.percona.com/percona-xtrabackup/latest/installation/apt_repo.html#apt-repo)]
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