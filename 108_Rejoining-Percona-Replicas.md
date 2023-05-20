# Preface

## <u>About</u>
This page provides instructions for rejoining a failed Primary Percona server as a new replication secondary server. Each step includes an identity that indicates which application should be used for the instructions that proceed. Examples are also provided for steps that have varying parameters depending on the context (server names, usernames, passwords, etc).

Note: Even though each new step indicates shelling into the server, it is not necessary often as you can continue on a previously open terminal that is already shelled into the server. The goal is to provide ease of understanding if a specific portion needs to be configured or changed in contrast from going through start to finish.

## <u>Example Values</u>
The following values will be used for the examples:

| Parameter                  | Value                   |
|----------------------------|-------------------------|
| User on VPS servers        | luke                    |
| Primary Percona Server     | b13.jmaconsulting.biz   |
| Secondary Percona Server   | ovh13.jmaconsulting.biz |

<br></br>

# Prerequisites
- Percona replication configured
  
<br></br>

# Main Documentation

## <u>1. Rejoin Failed Primary as New Secondary</u>

*Identity: Local Machine, Terminal*

```bash
# shell into Old Primary Percona server that has just failed and recovered
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b13.jmaconsulting.biz
```

<br></br>
*Identity: Old Primiary Percona Server, Terminal*
```bash
# Log into Percona with root password
$ mysql -uroot -p
```

<br></br>
*Identity: Old Primary Percona Server, MySQL Console*
```sql
/* configure old primiary percona to listen to the new promoted primary percona*/
mysql> CHANGE MASTER TO MASTER_HOST='[primary_percona_host].jmaconsulting.biz', MASTER_USER='repl', MASTER_PASSWORD='[password]', MASTER_AUTO_POSITION = 1, MASTER_SSL=1;

/* ===== example ===== */
mysql> CHANGE MASTER TO MASTER_HOST='ovh13.jmaconsulting.biz', MASTER_USER='repl', MASTER_PASSWORD='pass1234', MASTER_AUTO_POSITION = 1, MASTER_SSL=1;
```

<br></br>
*Identity: Old Primiary Percona Server, MySQL Console*
```sql
/* start replication on the secondary percona server */
mysql> START SLAVE;

/* check if replication is running */
mysql> SHOW SLAVE STATUS \G;
```
