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
* sudo hostnamectl set-hostname ansible01-daniel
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
* sudo hostnamectl set-hostname ansible02-daniel
* exit

***
### Controller (Ubuntu)
1. Configure IP address via netplan
* sudo nano /etc/netplan/00-installer-config.yaml

