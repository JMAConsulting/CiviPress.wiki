# Preface

## <u>About</u>
This page provides instructions for configuring the Vault Agent with auto-authentication using AppRole to allow for automatic Vault token renewal. This entails setting up Vault Agent, bash scripts, and cron jobs on the Percona servers and enabling AppRole for the HashiCorp Vault High Avaiability cluster. Each step includes an identity that indicates which application should be used for the instructions that proceed. Examples are also provided for steps that have varying parameters depending on the context (server names, usernames, passwords, etc).

Note: Even though each new step indicates shelling into the server, it is not necessary often as you can continue on a previously open terminal that is already shelled into the server. The goal is to provide ease of understanding if a specific portion needs to be configured or changed in contrast from going through start to finish.

## <u>Example Values</u>
The following values will be used for the examples:

| Parameter                  | Value                   |
|----------------------------|-------------------------|
| User on all Servers        | luke                    |
| Primary Percona Server     | b13.jmaconsulting.biz   |
| Secondary Percona Server   | ovh13.jmaconsulting.biz |
| Active Vault Server        | ovh12.jmaconsulting.biz |

<br></br>

# Prerequisites
- Percona Primary-Secondary replication servers configured
- Vault High Avaiability Cluster Configured
- LetsEncrypt SSL for Apache configured for all Vault servers and Percona servers
  
<br></br>

# Main Documentation

## <u>1. Enable AppRole Authentication on Vault</u> [[source](https://learn.hashicorp.com/tutorials/vault/approle)]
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
# enable AppRole
$ vault auth enable approle

# create a role that is linked to the policy previously created
$ cd /var/lib/vault
$ vault write auth/approle/role/percona token_policies="percona_policy_1" secret_id_num_uses=0 token_bound_cidrs="[IP_block_containing_primary_percona_server], [IP_block_containing_primary_percona_server]"

# NOTE: the IP addresses that are listed above to restrict token usage are IP blocks, meaning that it follows the form of [ip_address]/[block_size_value]. Log into OVH cloud to find the correct IP blocks. 

# DO NOT include the square brackets when using real IP blocks.

# read the role to verify that the IP addresses are restricted
$ vault read auth/approle/role/percona

# get role ID and record the value
$ vault read auth/approle/role/percona/role-id

# get a new secret ID and record the value. You will need them in the following step
$ vault write auth/approle/role/percona/secret-id token_bound_cidrs="[IP_block_containing_primary_percona_server], [IP_block_containing_primary_percona_server]"
```
<br></br>

## <u>2. Configure Vault Agent on Percona Servers</u> [[source](https://www.vaultproject.io/docs/agent/autoauth/methods/approle)]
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
$ vault agent -config=/var/lib/vault_agent/vault-agent-config.hcl
```

Repeat step 2 for the secondary percona server, taking note of values that need to be changed.

<br></br>
## <u>3. Add a New Percona MySQL User</u>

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
/* create a user (or just grant if the user is already created) with permissions to install and uninstall plugins */

/* note: this user will not need to be created again on the Secondary Percona server because it will have already been replicated */

mysql> CREATE USER 'renew_token_user'@'localhost' IDENTIFIED BY '[password]';
mysql> GRANT DELETE ON mysql.plugin TO 'renew_token_user'@'localhost';
mysql> GRANT INSERT ON mysql.plugin TO 'renew_token_user'@'localhost';
mysql> GRANT CONNECTION_ADMIN ON *.* TO 'renew_token_user'@'localhost';
```

<br></br>
## <u>4. Configure Bash Script and Cron Job</u>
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

