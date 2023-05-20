# Preface

## <u>About</u>
This page provides instructions for configuring a new VPS. Each step includes an identity that indicates which application should be used for the instructions that proceed. Examples are also provided for steps that have varying parameters depending on the context (server names, usernames, passwords, etc).

Note: Even though each new step indicates shelling into the server, it is not necessary often as you can continue on a previously open terminal that is already shelled into the server. The goal is to provide ease of understanding if a specific portion needs to be configured or changed in contrast from going through start to finish.

<br></br>

## <u>Example Values</u>
The following values will be used for the examples:

| Parameter                  | Value                   |
|----------------------------|-------------------------|
| User on Bare Metal Server  | luke                    |
| Bare Metal Server          | b.jmaconsulting.biz     |
| New VPS Server             | b12.jmaconsulting.biz   |

<br></br>

## IMPORTANT
For the CiviPress infrastructure, each of the individual components need to be spread over several different bare metal machines. Consider the following example:

Vault Active: b1.jmaconsulting.biz

Vault Standy A: c1.jmaconsulting.biz

Vault Standby B: d1.jmaconsulting.biz

Percona Primary: b2.jmaconsulting.biz

Percona Secondary: c2.jmaconsulting.biz

Front end: d2.jmaconsulting.biz

Notice that a Vault or Percona server is never found with another Vault or Percona server on the same bare metal server. If a bare metal server fails, the infrastructure will continue to function.

<br></br>

# Prerequisites
- SSH and sudo access to the bare metal server
  
<br></br>

# Main Documentation

## <u>1. Configure Virtual Mac on OVH</u>

*Identity: OVH Website*

- Login to OVH and access the [Control Panel](https://www.ovh.com/auth/)
- Click the 'Bare Metal Cloud' tab
- Click on the 'IP' tab
- Navigate to the IPv4 block which contains the IPv4 address that is going to be used for the VPS
  - Expand the dropdown to show all IPs in the block
  - Go to the first IP address that does not have a Virtual MAC
  - Note: if the last two IPs in the block are the only two left without a Virtual MAC, a new IP block will need to be purchased because they are reserved for 'preseed_ipv4_broadcast' and 'preseed_ipv4_gateway
  - Click the three dots on the right side of the IP address
  - Select 'Add a virtual MAC'
    - Select 'Create a new virtual MAC'
    - Select Type as 'ovh'
    - Give a name to the virtual machine
- Wait for a minute for the virtual MAC to finish configuring and refresh the page. You should now see a virtual MAC for the IP address

<br></br>
## <u>2. Configure the DNS CloudFlare</u>

*Identity: CloudFlare Website*

- Log into [CloudFlare account](https://dash.cloudflare.com/)
- Go into Joe's account
- Click 'jmaconsulting.biz'
- Click on DNS settings
- Click 'Add record'
  - Set Type to 'A'
  - Set name to hostname (ie. b12)
  - Set IPv4 address to the IP address used to create the new virtual MAC in the previous step
  - Set proxy status to off (it should say DNS only)
  - Set TTL to Auto
  - Save
- Click 'Add record'
  - Set Type to 'AAAA'
  - Set name to hostname (ie. b12)
  - Set IPv6 address using whatever convention the previous IPv6s are using
    - For example, the IPv6 for b10 is 'xxxx:xxxx:xxx:xxxx:1100::'
    - The IPv6 for b11 is 'xxxx:xxxx:xxx:xxxx:1200::'
    - Therefore, set b12 to 'xxxx:xxxx:xxx:xxxx:1300::'
  - Set proxy status to off (it should say DNS only)
  - Set TTL to Auto
  - Save

<br></br>
## <u>3. Configure Reverse DNS on OVH</u>

*Identity: OVH Website*
- Follow the previous steps to navigate to the page with the IP blocks
- Click on the pencil icon for 'Reverse DNS' and change the default rDNS to the host of the server (ie. b12.jmaconsulting.biz). 
  - <span style="color: red">Note: the host should be the same as the one you configured in CloudFlare</span>
- Click on the block used for IPv6 IP addresses. You should be able to see a list that corresponds to the AAAA records for the other hosts on CloudFlare.
- Click on the button at the bottom titled 'You can select an IPv6 from this block by clicking here.'
- Set the IP address to the IPv6 you configured in CloudFlare
- Set the reverse DNS to the same rDNS you set for the IPv4 address (ie. b12.jmaconsulting.biz)

<br></br>
## <u>4. Install Virt-Manager for OSX</u>

*Identity: Local Machine, Terminal*
```bash
# install homebrew (source: https://brew.sh/)
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# get the repository of virt-manager for homebrew
% brew tap jeffreywildman/homebrew-virt-manager
% brew install virt-manager virt-viewer
% brew edit gtk-vnc
```

<br></br>
*Identity: gtk-vnc config file*
```bash
# replace the existing code of this class completely with the following code
class GtkVnc < Formula
  desc "VNC viewer widget for GTK"
  homepage "https://wiki.gnome.org/Projects/gtk-vnc"
  url "https://download.gnome.org/sources/gtk-vnc/1.3/gtk-vnc-1.3.0.tar.xz"
  sha256 "5faaa5823b8cbe8c0b0ba1e456c4e70c4b1ae6685c9fe81a4282d98cf00a211d"
  license "LGPL-2.1-or-later"


  depends_on "gettext" => :build
  depends_on "gobject-introspection" => :build
  depends_on "meson" => :build
  depends_on "ninja" => :build
  depends_on "pkg-config" => :build
  depends_on "gnutls"
  depends_on "gtk+3"
  depends_on "libgcrypt"


  def install
    mkdir "build" do
      # This is workaround. MacOS has deprecate coroutine ucontext.
      # It needs to be fixed in gtk-vnc - use gthread coroutines.
      on_macos do
        system "meson", *std_meson_args, "-Dwith-coroutine=gthread", ".."
      end
      on_linux do
        system "meson", *std_meson_args, ".."
      end
      system "ninja", "-v"
      system "ninja", "install", "-v"
    end
  end


  test do
    system "#{bin}/gvnccapture", "--help"
  end
end
```

<br></br>
*Identity: Local Machine, Terminal*
```bash
# reinstsall virt-manager with the new configuration
% brew reinstall --build-from-source gtk
```

<br></br>
## <u>5. Add User to libvirt</u>

*Identity: Local Machine, Terminal*

```bash
# shell into Bare Metal Server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b.jmaconsulting.biz
```

<br></br>
*Identity: Bare Metal Server, Terminal*

```bash
# add your user
$ sudo adduser $USER libvirt

# ===== example =====
$ sudo adduser luke libvirt
```

<br></br>
## <u>6. Partition Bare Metal Server</u>

*Identity: Local Machine, Terminal*

```bash
# shell into Bare Metal Server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b.jmaconsulting.biz
```

<br></br>
*Identity: Bare Metal Server, Terminal*

```bash
# Verify that zpool command works. Note the name of the zfs pool configured.
# For the b server, it is 'zxb'
$ sudo zpool status

# List the partitions and note the naming convension
# For b, all partitions follow [name-of-zfs-pool]/[client-name].
# For example: zxb/b11
$ sudo zfs list

# create a new partition following the naming convention
$ sudo zfs create -V [size] zxXX/[client-name]

# ===== examples =====
# 40 GB Disk
sudo zfs create -V 40G zxb/b12
# 25 GB Disk
sudo zfs create -V 25G zxb/b12
```

<br></br>
## <u>7. Use the Ansible Script to Configure the New Server</u>

*Identity: Local Machine, Terminal*

```bash
# get the ansible script used to configure the server
# repository: https://lab.jmaconsulting.biz/jma/ansible-configuration/-/tree/main
$ git clone git@lab.jmaconsulting.biz:jma/ansible-configuration.git

# navigate into the folder and navigate to the host_vars folder
$ cd ansible-configuration/host_vars

# make a copy of one of the host configuration file to use as a template for the new VPS
$ sudo cp b11.jmaconsulting.biz b12.jmaconsulting.biz

# edit the file
$ sudo nano b12.jmaconsulting.biz
```

<br></br>
*Identity: b12.jmaconsulting.biz file*

```bash
# make the following changes using the example below

# old configuration for b11:
preseed_hostname: b11
preseed_ram_mb: 2048
preseed_macaddr: "b11_virtual_mac_address_on_OVH"
preseed_ipv4_address: b11_ipv4_address_on_OVH
preseed_ipv4_network: b11_ipv4_address_on_OVH
preseed_ipv4_broadcast: last_ip_addresss_used_in_ip_block_on_OVH
preseed_ipv4_gateway: second_last_ip_addresss_used_in_ip_block_on_OVH
preseed_ipv6_address: b11_ipv6_address_on_OVH/80
icinga2_ipv4_address: b11_ipv4_address_on_OVH
icinga2_ipv6_address: "b11_ipv6_address_on_OVH"

# New configuration for b12:
preseed_hostname: b12
preseed_ram_mb: 4096 # depends on the amount of ram you need
preseed_macaddr: "b12_virtual_mac_address_on_OVH"
preseed_ipv4_address: b12_ipv4_address_on_OVH
preseed_ipv4_network: b12_ipv4_address_on_OVH
preseed_ipv4_broadcast: last_ip_addresss_used_in_ip_block_on_OVH # unchanged
preseed_ipv4_gateway: second_last_ip_addresss_used_in_ip_block_on_OVH # unchanged
preseed_ipv6_address: b12_ipv6_address_on_OVH/80
icinga2_ipv4_address: b12_ipv4_address_on_OVH
icinga2_ipv6_address: "b12_ipv6_address_on_OVH"
```

<br></br>
*Identity: Local Machine, Terminal*

```bash
# open the host config file for the bare metal server
$ sudo nano ansible-configuration/host_vars/b.jmaconsulting.biz

# add the hostname to the list of kvm_hosts
...
- b12.jmaconsulting.biz
...

# open the production file
$ sudo nano ansible-configuration/production

# add the hostname to the list of hosts
...
b12.jmaconsulting.biz
...

# Run the script to generate the preseed file for the new VM
# Note: you will need to enter your user's sudo password for the bare metal server
% cd ansible-configuration
% ansible-playbook -l [bare_metal_server_hostname] --tags kvm-server-preseeds ./site.yml -i production -K

# ===== example =====
$ ansible-playbook -l b.jmaconsulting.biz --tags kvm-server-preseeds ./site.yml -i production -K
```

<br></br>
## <u>8. Run the Script Generated by Ansible</u>

*Identity: Local Machine, Terminal*

```bash
# shell into Bare Metal Server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b.jmaconsulting.biz
```

<br></br>
*Identity: Bare Metal Server, Terminal*

```bash
# become root user
$ sudo bash

# navigate to the preceeds folder for the host that was made in the previous step
# example: cd /etc/preseeds/b12.jmaconsulting.biz
$ cd /etc/preseeds/[hostname]

# run the sh file
$ ./start.sh
```

<br></br>
## <u>9. Start Installation Process of VPS</u>

*Identity: Local Machine, Terminal*

```bash
# shell into Bare Metal Server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b.jmaconsulting.biz
```

<br></br>
*Identity: Bare Metal Server, Terminal*

```bash
# use virsh console [host] to finish the installation
# example: sudo virsh console b12
$ sudo virsh console [virtual machine name]
```

<br></br>
*Identity: Bare Metal Server, Terminal, New VPS Installation Screen*
```bash
# Follow the prompts and set values as seen below
Detect keyboard layout: no
Configure the keyboard: English (US)
Keyboard layout: English (US)
Configure the network: Configure the network manually
IPv4 address: preseed_ipv4_address_in_config_file
Netmask: preseed_ipv4_netmask_in_config_file
Gateway: preseed_ipv4_gateway_in_config_file
Name server address: preseed_ipv4_nameservers_in_config_file
Ubuntu archive mirror country: Canada
Parition disks: Guided - use entire disk and set up encrypted LVM
Write changes to the disks and configure LVM: yes
Partition passphrase: probably get it from Seamus
Wrte changes to disk: yes
Manage updates: no automatic updates

#Note: You will not be able to use virsh console to access the server after the install. This is because the disk is encrypted and needs to be decrypted to move forward. We need a GUI for this. Follow the proceeding steps with virt-manager to achieve this.
```

<br></br>
## <u>10. Use Virt-Manager to Finish the Installation</u>

*Identity: Local Machine, Terminal*

```bash
# run virt-manager with ssh to see all the virtual machines running on the bare metal server
$ virt-manager -c 'qemu+ssh://[user]@[host_of_bare_metal].jmaconsulting.biz/system?socket=/var/run/libvirt/libvirt-sock' --no-fork

# ===== example =====
$ virt-manager -c 'qemu+ssh://luke@b.jmaconsulting.biz/system?socket=/var/run/libvirt/libvirt-sock' --no-fork

# open the GUI for the VPS (ie. b12) being installed by double clicking the VM in the GUI and input the disk passphrase the unlock the disk
# Note: you may need to force reboot the VM if it is unresponsive when you first open it (drop down arrow on the top bar -> Force Reset)
```

<br></br>
## <u>11. Get Seamus' Login for the New VPS</u>

*Identity: Local Machine, Terminal*

```bash
# shell into Bare Metal Server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b.jmaconsulting.biz
```

<br></br>
*Identity: Bare Metal Server, Terminal*

```bash
# get the password for the 'seamus' user on new server
$ grep user-pass /etc/preseeds/xxxx.jmaconsulting.biz/preseed.cfg

# ===== example =====
$ grep user-pass /etc/preseeds/b12.jmaconsulting.biz/preseed.cfg
```

<br></br>
## <u>12. Shell into New VPS and Configure New User</u>

*Identity: Local Machine, Terminal*

```bash
# shell into new VPS as Seamus, using the password previous copied
$ ssh seamus@[host]

# ===== example =====
$ ssh seamus@b12.jmaconsulting.biz
```

<br></br>
*Identity: New VPS Server, Terminal*

```bash
# edit the grub config file
$ sudo nano /etc/default/grub
```

<br></br>
*Identity: grub config file*

```bash
# set the following value as seen bellow
GRUB_CMDLINE_LINUX="console=ttyS0"
```

<br></br>
*Identity: New VPS Server, Terminal*
```bash
# update grub
$ sudo update-grub

# add a new user to the server
$ sudo useradd -m -G sudo -U luke

# set a new password for the new user
$ sudo passwd luke

# upgrades
$ sudo do-release-upgrade
```

<br></br>
## <u>13. Shell back into server and unseal the disk</u>

*Identity: Local Machine, Terminal*

```bash
# shell bare metal server
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b.jmaconsulting.biz
```

<br></br>
*Identity: Bare Metal Server, Terminal*

```bash
# use virsh console and unseal the disk
# example: sudo virsh console b12
$ sudo virsh console [virtual machine name]
```

<br></br>
## <u>14. Shell into New VPS as New User</u>

*Identity: Local Machine, Terminal*

```bash
# shell into new VPS as new user, using the sudo password that was just created
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b12.jmaconsulting.biz
```

<br></br>
*Identity: New VPS Server, Terminal*

```bash
# configure bash
$ chsh -s /bin/bash

$ exit
```

<br></br>
*Identity: Local Machine, Terminal*
```bash
# copy the public key for your local machine
$ sudo cat ~/.ssh/id_rsa.pub

# shell back into VPS to allow changes to take place
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b12.jmaconsulting.biz
```

<br></br>
*Identity: New VPS Server, Terminal*

```bash
# create the ssh director
$ mkdir .ssh

# navigate to the new folder and paste the public key into the authorized_keys file
$ cd .ssh
$ sudo nano authorized_keys

$ exit
```

<br></br>
*Identity: Local Machine, Terminal*
```bash
# Test if SSH is working
$ ssh [user]@[host]

# ===== example =====
$ ssh luke@b12.jmaconsulting.biz
```

<br></br>
## <u>15. Run common all tag on new server</u>

*Identity: Local Machine, Terminal*
```bash
# Run the script to generate the preseed file for the new VM
# Note: you will need to enter your user's sudo password for the bare metal server
% cd ansible-configuration
% ansible-playbook -l [new_server_host] --tags common-all ./site.yml -i production -K

# ===== example =====
$ ansible-playbook -l b12.jmaconsulting.biz --tags common-all ./site.yml -i production -K
```