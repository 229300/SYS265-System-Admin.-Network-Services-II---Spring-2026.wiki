## My Proxmox Environment
Please Power down and say goodbye to web, nmon, and docker.  These systems will be deleted later this week. You keep ad01, fw01, mgmt01 and wks01. You have new VMs, controller(ubuntu), ansible1(centos), and ansible2(rocky)

## Networking
**Connect all to the LAN**

* controller: 10.0.5.90
* ansible1: 10.0.5.91
* ansible2: 10.0.5.92 

## Linux Accounts
Create the following Linux accounts:
* On controller, create a named sudo user **daniel**, & another sudo user named **deployer**
* On ansible1 and ansible2, create a sudo user named ‘deployer’
* All deployer passwords should be the same

##### Note: Creating a sudo user on Rocky Linux and CentOS is the same, as both are RHEL-based distributions, but it is different from the process on Ubuntu, which is Debian-based.
##### Rocky Linux and CentOS use the wheel group
##### Ubuntu uses the sudo group

## Check the version on each VM
cat /etc/os-release

### Controller: 
Create a new user with my own password
* sudo useradd -m daniel && sudo passwd daniel

Add daniel to the sudo group (Debian "admin" group)
* sudo usermod -aG sudo daniel

Change my root account password from champlain password
* sudo passwd root

Change the system hostname to whatever is appropriate
* sudo hostnamectl set-hostname controller-daniel

***


Create a new user with my own password
* sudo useradd -m deployer && sudo passwd deployer

Add daniel to the sudo group (Debian "admin" group)
* sudo usermod -aG sudo deployer
* exit


***
### Ansible1
Create a new user with my own password
* sudo useradd -m deployer && sudo passwd deployer

Add daniel to the wheel group (Rocky's "admin" group)
* sudo usermod -aG wheel deployer

Change my root account password from champlain password
* sudo passwd root

Change the system hostname to whatever is appropriate
* sudo hostnamectl set-hostname **ansible01-daniel**
* exit


***
### Ansible2
Create a new user with my own password
* sudo useradd -m deployer && sudo passwd deployer

Add daniel to the wheel group (Rocky's "admin" group)
* sudo usermod -aG wheel deployer

Change my root account password from champlain password
* sudo passwd root

Change the system hostname to whatever is appropriate
* sudo hostnamectl set-hostname **ansible02-daniel**
* exit

***
### Controller (Ubuntu) adding to domain
1. Check ens (network interface)
* ls /sys/class/net
2. Configure IP address via netplan
* sudo nano /etc/netplan/00-installer-config.yaml
* Looks like:
<img width="1667" height="526" alt="image" src="https://github.com/user-attachments/assets/7a51537d-3a80-4f09-adad-97917848f78a" />

* sudo chmod 600 /etc/netplan/00-installer-config.yaml
* sudo netplan apply (should give no warnings)
3. Add IP address to DNS Server / Create DNS records for controller-daniel
* Navigate to mgmt01 VM --> Server manager --> DNS Manager --> Forward Lookup Zone
* New 'A' Host:
<img width="383" height="392" alt="image" src="https://github.com/user-attachments/assets/894ece45-f822-4090-8a33-7cc103b1e4fe" />

### Ansible1 (centos)
1. set IP address using **sudo nmtui** (i set the hostname earlier but if i didn't i wiould do it here)
##### Remember: Always navigate to IPv4 and Change it to Manual NOT Automatic
2. Edit a Connection
* Looks like: 
<img width="666" height="586" alt="image" src="https://github.com/user-attachments/assets/fc1b6415-a687-415c-a8de-e361ae164e24" />

3. Restart Network for changes to take effect
* sudo systemctl restart NetworkManager
* ip addr (to display new IP)
* Looks like:
<img width="1414" height="315" alt="image" src="https://github.com/user-attachments/assets/35b38450-7dca-4954-9bab-f717dc73245d" />

4. Add IP address to DNS Server via mgmt01
* Server manager --> DNS Manager --> Forward Lookup Zone
* New 'A' Host:
<img width="381" height="392" alt="image" src="https://github.com/user-attachments/assets/876b6ee2-6379-4ba7-ab52-21fe5bd110ce" />

### Ansible2 (rocky)
1. set IP address using **sudo nmtui**
2. Edit a Connection
* Looks like: 
<img width="673" height="867" alt="image" src="https://github.com/user-attachments/assets/2fd6c1c6-0f76-4e54-b2a2-de81a0b6080b" />

3. Restart Network for changes to take effect
* sudo systemctl restart NetworkManager
* ip addr (to display new IP)
* Looks like:
<img width="1416" height="322" alt="image" src="https://github.com/user-attachments/assets/f8d30d3f-61b4-4bb2-b6c6-7699b7951b8d" />

4. Add IP address to DNS Server via mgmt01
* Server manager --> DNS Manager --> Forward Lookup Zone
* New 'A' Host:
<img width="382" height="394" alt="image" src="https://github.com/user-attachments/assets/b5d43baa-34f1-4f9a-801e-01c7685b0bab" />

5. Check DNS Manager Catalog:
<img width="833" height="584" alt="image" src="https://github.com/user-attachments/assets/feb76ffa-c019-48e9-ab0d-1da9c756530f" />


### Disable SSH Root Login for all 3 Systems
##### Disabling SSH root login is a standard security best practice and is not necessary to access your systems, provided you have another user account with administrative (sudo) privileges.
##### Blocks Direct Root Access: It prevents anyone from logging in directly as the "root" user via SSH, even if they have the correct password or SSH key.

* sudo nano /etc/ssh/sshd_config
* Uncomment and Edit PermitRootLogin:
<img width="947" height="709" alt="image" src="https://github.com/user-attachments/assets/20df0cb6-c699-4bbe-af84-a4c75e72eeec" />

* sudo systemctl restart ssh





