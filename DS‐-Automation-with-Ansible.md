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

1. Controller
* sudo nano /etc/ssh/sshd_config
* Uncomment and Change PermitRootLogin to **no**:
<img width="947" height="709" alt="image" src="https://github.com/user-attachments/assets/20df0cb6-c699-4bbe-af84-a4c75e72eeec" />

* sudo systemctl restart ssh

2. Ansible1
* Install nano: **sudo dnf install -y nano**
* sudo dnf upgrade -y nano
* sudo nano /etc/ssh/sshd_config
* Uncomment and Change PermitRootLogin to **no**
* sudo systemctl restart sshd
* sudo systemctl status sshd

3. Ansible2
* sudo dnf install -y nano
* sudo dnf upgrade -y nano
* sudo nano /etc/ssh/sshd_config
* Uncomment and Change PermitRootLogin to **no**
* sudo systemctl restart sshd
* sudo systemctl status sshd

### Check Connection/DNS via **ssh**, **nslookup**, and **ping**
1. SSH from mgmt01-daniel via PuTTY to controller-daniel (**login as daniel NOT deployer**):
<img width="503" height="490" alt="image" src="https://github.com/user-attachments/assets/d6bbe4f3-1717-444c-95ad-d1caf50f9014" />

* Type **bash** to begin
2. Nslookup:
* nslookup controller-daniel ad01-daniel
3. Check Connection via Ping
* ping -c1 ansible01-daniel
* ping -c1 ansible02-daniel
* ping -c1 champlain.edu
* Looks like:
<img width="696" height="787" alt="image" src="https://github.com/user-attachments/assets/6233ad6b-906b-4730-99bb-a806cf85a0cf" />

### Testing Deployer Account
1. Do the following commands:
* sudo su - deployer
* sudo -i
<img width="1190" height="314" alt="image" src="https://github.com/user-attachments/assets/798def3e-59ce-4e65-8a87-921d1baa1f71" />

### Installing Ansible
* Install command: **sudo apt install ansible sshpass python3-paramiko -y**
* ansible --version
* Looks like:
<img width="2567" height="379" alt="image" src="https://github.com/user-attachments/assets/a4566860-f7b6-44c4-9dbf-ded397e58003" />

### Create /etc/sudoers.d/sys265 on all Linux systems
1. On mgmt01 **ssh** into **controller-daniel** and login as **deployer**
* sudo visudo -f /etc/sudoers.d/sys265
##### Research: Using **visudo** is critical because it checks your syntax for errors before saving. A single typo in a sudoers file can lock you out of administrative access.
* Edit the file:
<img width="567" height="130" alt="image" src="https://github.com/user-attachments/assets/3b5f12c6-a123-46e9-b278-b978dedc8bc5" />

2. On mgmt01 **ssh** into **ansible01-daniel** and login as **deployer**
* sudo visudo -f /etc/sudoers.d/sys265
* Edit the file:
<img width="511" height="166" alt="image" src="https://github.com/user-attachments/assets/347710c8-d78a-4d0c-94e5-d5f834d7ae24" /> 

3. On mgmt01 **ssh** into **ansible02-daniel** and login as **deployer**
* sudo visudo -f /etc/sudoers.d/sys265
* Edit the file:
<img width="523" height="152" alt="image" src="https://github.com/user-attachments/assets/dfbd2d9a-de46-491c-a8f6-9fffe2d47609" />

### Generate RSA Key pair on Controller with a **passphrase protected private key**
1. Generating the key pair 
* ssh-keygen -t rsa (creates a public and private key pair)
* Use defualt directory to save key (by hitting enter) (saves the key to the file /home/deployer/.ssh/id_rsa)
* input passphrase
* Looks like: 
<img width="730" height="461" alt="image" src="https://github.com/user-attachments/assets/b1201d8a-1b57-4da8-a956-ca184c6369b6" />

2. Using **ssh-copy-id**, add **deployer@controller's** public key to the deployer accounts on ansible01 and ansible02
* ssh-copy-id deployer@ansible01-daniel
* Looks like:
<img width="729" height="340" alt="image" src="https://github.com/user-attachments/assets/29da7d02-a261-404f-a5aa-9ec02072ea3c" />

* ssh-copy-id deployer@ansible02-daniel
* Looks like:
<img width="730" height="361" alt="image" src="https://github.com/user-attachments/assets/f3d640a2-22f6-4f62-be8a-13ddf7f0463c" />

### Demonstrate passwordless login for Ansible boxes
1.
<img width="1251" height="141" alt="image" src="https://github.com/user-attachments/assets/46368da7-08fb-462d-9775-1ddad0ab2e14" />

* eval $(ssh-agent)
* ssh-add -t 14400
2. **Passwordless SSH** to ansible01 and ansible02 via **deployer@controller-daniel**
* ssh deployer@ansible01-daniel
* ssh deployer@ansible02-daniel
* Looks like:
<img width="732" height="311" alt="image" src="https://github.com/user-attachments/assets/e04c94ba-48cc-4b62-916d-33cd5d634f80" />

### First run
1. ##### Setup the following directory hierarchy and inventory file on controller-daniel. The assumption is that ansible01-daniel and ansible02-daniel resolve via DNS. Run the first ansible ping.

* pwd 
* mkdir -p ansible/roles 
* cd ansible/ 
* echo ansible01-daniel >> inventory.txt
* echo ansible02-daniel >> inventory.txt 
* cat inventory.txt 
* ansible all -m ping -i inventory.txt
* Looks like:
<img width="1706" height="1543" alt="image" src="https://github.com/user-attachments/assets/e8b0a11f-8aaa-4b75-8c4d-1490d005cca6" />

### Ad-hoc commands
1. These are one-off commands that are executed on the command of an ansible control node
* Example:
<img width="1193" height="118" alt="image" src="https://github.com/user-attachments/assets/de154c9b-295a-45f7-8831-ed037ca26cd6" />

2. My own ad-hoc command:
* Command: **ansible all -a "df -h" -i inventory.txt** (This command displays the disk space usage on all your managed nodes in a human-readable format)
* Breakdown of Command: 
<img width="1203" height="910" alt="image" src="https://github.com/user-attachments/assets/d323884d-08d8-46cf-abef-9a2df0bf4c10" />

* Looks like:
<img width="1287" height="605" alt="image" src="https://github.com/user-attachments/assets/39d7c3f5-1743-4370-a57a-165a424d1c16" />

3. Update your inventory to categorize your ansible02 host by type. Then test ping against just the hosts under the [webmin] tag
* nano inventory.txt
* Add **[webmin]** in between the ansibles
* Inside nano looks like:
<img width="804" height="119" alt="image" src="https://github.com/user-attachments/assets/f298b1ec-5813-4778-8b7e-8e267b944d04" />

* Wanted output:
<img width="710" height="261" alt="image" src="https://github.com/user-attachments/assets/9eb0dc5b-1138-4f2f-9b21-b670749325e0" />

### Webmin Playbook Installation
1. <img width="924" height="177" alt="image" src="https://github.com/user-attachments/assets/2bc92de3-b6e9-48e9-a5f0-8c75a6b8bb90" />

2. Change directories to roles and create the **.webmin.yml** file
##### Note: I used **.webmin.yml** (with a dot). Usually, files starting with a dot are **"hidden"** in Linux. It's cleaner to name the new one ansible01_deploy.yml **without the leading dot**, but either works.  If I want to view my .webmin.yml file I need to use the command: **ls -a**.  If I want to change the file name so it's no longer hidden I do the command: **mv .webmin.yml webmin.yml**.
* cd roles
* nano .webmin.yml
* Paste this information into .webmin.yml: 
<img width="2570" height="1552" alt="image" src="https://github.com/user-attachments/assets/61d8958d-6202-4ccb-994a-5c57de566678" />
<img width="2566" height="187" alt="image" src="https://github.com/user-attachments/assets/e23a397c-5b92-450d-b287-dfbf1e1a2049" />

* cd .. (leave roles and change to ansible)
3. Execute the playbook:
* ansible-playbook -i inventory.txt roles/.webmin.yml
* Looks like:
<img width="2564" height="1544" alt="image" src="https://github.com/user-attachments/assets/e839a2d6-9318-44a4-9f94-1e2badc1aa20" />

4. **The reason that webmin only executes on ansible02 is because we labeled it as so in the **inventory.txt** file with [webmin]. I organized it so ansible02-daniel is under a group header called [webmin].  This is done by placing [webmin] above ansible02 in the **inventory.txt** file.**

### Login to webmin as root@ansible02
1. Navigate to a browser via mgmt01-daniel and search:
* **https://ansible02-daniel.daniel.local:10000**
* Continue through the warning:
<img width="1314" height="852" alt="image" src="https://github.com/user-attachments/assets/dfadc82e-b676-4939-95f1-0196dca1b057" />

* Login Page looks like:
<img width="1416" height="889" alt="image" src="https://github.com/user-attachments/assets/81324c8b-9647-4819-b7eb-2924dc00e268" />

* Sign in with **root** as username and password (i set earlier)
* Looks like:
<img width="1417" height="880" alt="image" src="https://github.com/user-attachments/assets/33e9a374-f852-466e-b425-a2ccb9e03f2b" />

### Install your own role with Ansible Galaxy
1. I'm going to try installing **patch management**
##### In simple terms, patch management is the process of finding, testing, and installing updates (patches) to the software and operating system on your computers
2. Now I Update my inventory to categorize my ansible01-daniel host by type. Then test ping against just the hosts under the [patching] tag (which is ansible01)
3. Via **deployer@controller-daniel** in the **ansible directory**:
* nano inventory.txt
* Add [patching] in above ansible01
* Inside nano looks like:
<img width="1473" height="280" alt="image" src="https://github.com/user-attachments/assets/ff9d181c-2ba1-415d-a160-af30d338f9fb" />

* ansible patching -m ping -i inventory.txt
* Looks like:
<img width="714" height="295" alt="image" src="https://github.com/user-attachments/assets/ebecf76e-b934-4acd-9ad3-00ac7a7c9bdb" />

##### NOTE!: I realized when I did the command: **ansible patching -m ping -i inventory.txt**, I was prompted for my passphrase, this was not the case last time I did this ping for webmin.  Then I remembered two commands from before:
* eval $(ssh-agent)
* ssh-add -t 14400
* Looks like:
<img width="1305" height="1027" alt="image" src="https://github.com/user-attachments/assets/496ad287-f1c0-4939-98b4-0eedd7135e6c" />


### Patch Management Playbook Installation
1. Install the roles
* ansible-galaxy role install alemorvan.patchmanagement -p roles/
* Looks like:
<img width="1691" height="314" alt="image" src="https://github.com/user-attachments/assets/5c4ec102-953f-411d-a1f4-1ac043f46e03" />

2. Change directories to **roles/** and create the **patching.yml** file
* cd roles
3. Create the Playbook:
* nano patching.yml
* Paste the playbook info into **patching.yml**:
<img width="1460" height="434" alt="image" src="https://github.com/user-attachments/assets/c41e8345-0171-40c5-8733-e4bf33f8e3bf" />

4. Breakdown of playbook:
##### The Header (---) YAML Start- These three dashes signify the beginning of a YAML file
##### name- Install Patch Management on CentOS: This is a human-readable label
##### hosts: patching- This tells Ansible which group of servers to target. It will look for the [patching] header I added to the inventory.txt file
##### become: yes- This is a security instruction. It tells Ansible to "become" the root user (using sudo) on the target machine
##### tasks:- This starts the list of specific actions Ansible will take on the server
##### name: Update all system packages- This is a label for this specific step, I will see this text right before the task runs
##### dnf:- This is the module Ansible uses to manage software on modern Red Hat-based systems like Rocky Linux 9 and CentOS 8/9
##### name: "*"- The asterisk is a wildcard. It tells the dnf module to look at every single package currently installed on the system
##### state: latest- This is the "goal" state. It tells Ansible: "Check the official repositories; if there is a newer version of any package available, download and install it."
* cd .. (change directory back to ansible)
5. Optional Ping Again
* ansible patching -m ping -i inventory.txt
* Should display success
6. Execute the playbook:
* ansible-playbook -i inventory.txt roles/patching.yml
* Looks like:
<img width="1890" height="989" alt="image" src="https://github.com/user-attachments/assets/a4b44d50-1583-4238-9da7-46791e9dc552" />

7. Provide a screenshot of my new service functionality from a remote client perspective **(controller-daniel)**
* ansible patching -a "dnf check-update" -i inventory.txt
* Looks Like:
<img width="1556" height="243" alt="image" src="https://github.com/user-attachments/assets/b3bc318c-efd3-49f9-99a2-2925f3a289fe" />

#### This is the best **"proof"** because if the patching was successful, this command should return **0** or **"No packages marked for update."**

### Windows Automation
1. Preparing MGMT01 for Ansible
* Open Services Applicationas an Administrator: Windows Search- **Services**
* Locate and Open: **Windows Update**
* Change from Manual to **Automatic**
* Looks like:
<img width="458" height="524" alt="image" src="https://github.com/user-attachments/assets/5c0f1133-f07a-4fa1-bb79-8387638605e0" />

* Apply the changes
2. Start Windows Update Service
* Looks like:
<img width="489" height="21" alt="image" src="https://github.com/user-attachments/assets/122e5d44-bb8e-496c-8b7e-e8430653dfea" />

### Install **OpenSSH Server** via Powershell Admin Prompt
1. On mgmt admin powershell:
2. Check for what we have installed:
* Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'
* Looks like:
<img width="806" height="358" alt="image" src="https://github.com/user-attachments/assets/268834a7-8ef3-44b1-9383-78e03f2d0155" />
#### This shows that the OpenSSH.Client is installed and the OpenSSH.Server is not.  Next step is to install **OpenSSH.Server**!

3. Install OpenSSH.Server:
* Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
* Should display:
<img width="780" height="153" alt="image" src="https://github.com/user-attachments/assets/1d0eedce-38bf-4c98-b333-0c614cb18cab" />

* Start-Service sshd (outputs warning)
* Set-Service -Name sshd -StartupType 'Automatic'
* Start-Service sshd (now its clean)
4. Check for what's installed again:
* Looks like:
<img width="817" height="177" alt="image" src="https://github.com/user-attachments/assets/c22ba920-ce2d-440d-a508-a8f8c5bf3867" />

### Set Powershell to be the Default Shell for SSH
* Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
#### This command modifies the Windows Registry to change how PowerShell asks for credentials.  
* New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
#### This command sets PowerShell as the default shell for anyone connecting to that Windows machine via SSH

### SSH into mgmt01
1. Navigate to controller-daniel VM
2. From deployer@controller-daniel ansible directory:
* ssh daniel.scott-adm@daniel.local@mgmt01-daniel
* Looks like:
<img width="831" height="216" alt="image" src="https://github.com/user-attachments/assets/e534fde8-9f98-4488-9721-ccd2458673a7" />

3. Update Inventory file to add a new group called windows with mgmt01-yourname as the host in that group.  Also include the variables associated with that group [windows:vars]
* exit ssh
* Should be back on deployer@controller-daniel in the ansible directory
* nano inventory.txt
* Add [windows] in above mgmt01-daniel
* Add [windows:vars] above ansible_shell_type=powershell
* Inside nano looks like:
<img width="1473" height="280" alt="image" src="https://github.com/user-attachments/assets/ff9d181c-2ba1-415d-a160-af30d338f9fb" />

* cat inventory.txt (should match the teachers)
* ansible windows -i inventory.txt -m win_ping -u daniel.scott-adm@daniel.local --ask-pass
* Looks like:
<img width="2071" height="239" alt="image" src="https://github.com/user-attachments/assets/1838d7aa-af61-4185-91b6-0865165ad621" />

4. Updating Inventory for wks01:
* nano inventory.txt
* Add [windows] in above wks01-daniel
* Inside nano looks like:
<img width="810" height="271" alt="image" src="https://github.com/user-attachments/assets/ca52760b-d2e3-44bc-af60-107d8d722008" />


5. Add wks01 to your inventory under the windows category.  If I rerun the win_ping  I will likely get the following common error:
<img width="1243" height="432" alt="image" src="https://github.com/user-attachments/assets/01d79bda-56b6-4c75-b02a-04f8b509d270" />

6. I can fix this in one of two ways.  The first would be to ssh into wks1 first and accept the key. The second would be to ignore unknown hosts and you would do so by adding the following file to the directory in which you are running your ansible commands

7. Adding ansible.cfg in "ansible" directory:
* pwd
* nano ansible.cfg
* Looks like:
<img width="799" height="116" alt="image" src="https://github.com/user-attachments/assets/a991b7b8-418c-43da-944c-568be734ee85" />

* cat ansible.cfg (verify)
8. Rerun the ping:
* ansible windows -i inventory.txt -m win_ping -u daniel.scott-adm@daniel.local --ask-pass

# Didn't work for me workaround time
1. Navigate to wks01-daniel
2. Navigate to Services Application / Windows Search: Services
3. Navigate to Windows Update
4. Change Windows Update Startup Type: From Manual to **Automatic**
* Apply the changes
5. Run PowerShell as an Administrator
6. Do these commands:
* New-NetFirewallRule -Name sshd -DisplayName 'Allow SSH' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
* Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'
* OpenSSH.Server is most likely **NotPresent** 
7. Install OpenSSH.Server
* Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
* Looks like:
<img width="820" height="197" alt="image" src="https://github.com/user-attachments/assets/c97b041e-32f3-4e77-b080-0577dfe175f7" />

8. Ensure SSH is Running:
* Start-Service sshd (outputs warning)
* Set-Service -Name sshd -StartupType 'Automatic'
* Start-Service sshd (now its clean)
9. Set Powershell to be the Default Shell for SSH
* Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true  
* New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
10. Test Connectivity from **controller-daniel** to **wks01-daniel**
* ssh daniel.scott-loc@daniel.local@wks01-daniel
* Should be successful
* ping 10.0.5.150
* Looks like:
<img width="1332" height="604" alt="image" src="https://github.com/user-attachments/assets/bdd4e9ed-a30f-401b-aa8e-8d3a2f9055f1" />
11. Rerun win_ping
* ansible windows -i inventory.txt -m win_ping -u daniel.scott-adm@daniel.local --ask-pass
* Looks like:
<img width="1837" height="1050" alt="image" src="https://github.com/user-attachments/assets/86303a22-2313-422c-bb95-755ef4e4fb51" />

##### Throw one of these in there if it still doesn't work but it should now.  Also ensure the forward lookup and reverse lookups are pointing to the same IP address. The (I believe) Optional command: # This enables the built-in rule for IPv4 pings
Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"

### Software deployment using win_chocolatey
1. Construct a new playbook within the roles directory called **windows_software.yml**. This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role. The list of tasks below will use a module called [win_chocolatey](https://chocolatey.org/) which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.
2. Navigate to controller-daniel **ansible/roles/** directory
* Most likely already in ansible directory
* cd roles
* nano windows_software.yml
* Looks like:
<img width="848" height="246" alt="image" src="https://github.com/user-attachments/assets/4dffee32-03e0-492f-b1af-a984dd3244ab" />

### Installation
1. cd ..
2. cat roles/windows_software.yml
3. Execute the playbook:
* ansible-playbook -i inventory.txt roles/windows_software.yml -u daniel.scott-adm@daniel.local --ask-pass
* Looks like:
<img width="2233" height="1344" alt="image" src="https://github.com/user-attachments/assets/8e9a8ee5-64ab-40c1-a098-5dd77b77f01b" />

### Adding Notepad++ to wks01 and mgmt01
1. See if you can figure out how to add the Notepad++ for windows package to wks1 and mgmt01.  Rerun your playbook.
2. Add a line in the windows_software.yml file that says **notepadplusplus**
* cd roles
* nano windows_software.yml
* Looks like: 
<img width="856" height="252" alt="image" src="https://github.com/user-attachments/assets/6ecd06ac-3b5d-4fb2-9ee9-d1e7d0a8ef0f" />

* cd ..
3. Re-run Playbook:
<img width="2042" height="1278" alt="image" src="https://github.com/user-attachments/assets/b2495aba-2f91-4ec2-9253-d8b9d8e918f2" />


### SSH to mgmt01 and Prove Notepad++ Installation
1. ssh daniel.scott-adm@daniel.local@mgmt01-daniel
2. Do these commands:
<img width="1368" height="658" alt="image" src="https://github.com/user-attachments/assets/11ed04c6-3c21-4941-84f1-c69fac9d8ca4" />














***
#### Link to Docs: https://docs.google.com/document/d/1L8nEN4oF1u7NbXo-N0hTY4ZKJZop3OEDSXC8rO6gbpA/edit?tab=t.0#heading=h.qt02ywaf56w2

##### Best Google AI Link: https://www.google.com/search?q=how+do+i+Disable+SSH+Root+Login+via+sudo+nano+%2Fetc%2Fssh%2Fsshd_config&sca_esv=80b90e68a26a4cba&sxsrf=ANbL-n48yKtgM5PHVfBgGQwIuoOkI-cbsg%3A1771970320479&source=hp&ei=EB-eaeyUEcXe2roP6IzUkQI&iflsig=AFdpzrgAAAAAaZ4tIKX5T2iC4qD_oF34Z3PaGkxHuJ5z&aep=22&ved=0ahUKEwjs3Pjrj_OSAxVFr1YBHWgGNSIQteYPCBo&oq=&gs_lp=Egdnd3Mtd2l6IgBIAFAAWABwAHgAkAEAmAEAoAEAqgEAuAEByAEAmAIAoAIAmAMAkgcAoAcAsgcAuAcAwgcAyAcAgAgA&sclient=gws-wiz&mstk=AUtExfAAJfgDoxP6vRX4anatBv83gPz6MYTiu60jF8v64FQCo6BfYuxI4DSSD9ISia7yDVreosGjnRGGPOyHin8SM0SoXyjpIeK58iNiknAn8YOg7Pp2P4c5lj_P4ejPF_WF74gFQfS8sG0c1OCIT-KYCzRtwkW2IFlEqhFzqnwB0dqZtH5mqWvNhh8Z4gMpGKVWMySdi_nXZrncuUrKKUEq9sDuEXkcGQnlNOplKNKbaBYIy3sTCwyC6vXAhw9ZZb3nffvsNPGwOOJCTC4hq2eqg2wSpofCsEhHOLc&csuir=1&lns_mode=cvst&udm=50