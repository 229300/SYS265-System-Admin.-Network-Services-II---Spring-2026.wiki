53531/tcp

scan for all possible ports

-d is necessary

***
## To begin enter bash:
<img width="223" height="35" alt="image" src="https://github.com/user-attachments/assets/0ec3e553-ba05-4829-9ff4-b91e81149844" />


***
### Create a new user with my own password

* sudo useradd -m daniel && sudo passwd daniel

### Add **daniel** to the sudo group (Debian "admin" group)
* sudo usermod -aG sudo daniel

### Change my root account password from champlain password

* sudo passwd root

### Change the system hostname to whatever is appropriate 

* sudo hostnamectl set-hostname docker01-daniel
* exit

### Configure Network settings with Netplan
* sudo nano /etc/netplan/00-installer-config.yaml
* Looks like:
<img width="1276" height="633" alt="image" src="https://github.com/user-attachments/assets/3ef8c9e4-5a21-4b9e-bc58-76e1e78892d6" />
* 