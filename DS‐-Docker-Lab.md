AI link help: https://www.perplexity.ai/search/this-is-my-ubuntu-vm-how-do-i-VtkTdTcBS12boqCzuhQu2Q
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
<img width="835" height="292" alt="image" src="https://github.com/user-attachments/assets/d6664694-bf31-40b6-be90-b44ea2d0d8b9" />

* sudo netplan apply
* ip addr to ensure changes:
<img width="828" height="283" alt="image" src="https://github.com/user-attachments/assets/c5826a45-0d00-4021-8f87-5d80fd3d0c33" />



### Error from original sudo netplan apply
* Looks like:
<img width="1287" height="208" alt="image" src="https://github.com/user-attachments/assets/1cc1c872-b4e1-45cd-989d-c1b86fcf0766" />

* sudo nano /etc/hosts
* Looks like:
<img width="758" height="220" alt="image" src="https://github.com/user-attachments/assets/1659082a-ad9d-46e7-b15c-6044676abf2a" />

### Update cloud.cfg to save the new hostname
* Looks like:
<img width="777" height="314" alt="image" src="https://github.com/user-attachments/assets/236f10ee-8dc2-42e6-ad5a-cfe0448a5f4e" />

Alternatively, to make the hostname persistent you can use the command:
* sudo hostnamectl set-hostname my.persistent.hostname 

But I updated the cloud.cfg

### Disable remote root SSH
* sudo nano /etc/ssh/sshd_config
* Uncomment and Set PermitRootLogin to no
* Looks like:
<img width="805" height="482" alt="image" src="https://github.com/user-attachments/assets/3735d52d-57b1-4de6-b372-941e7bd1da53" />

* sudo systemctl restart ssh
* sudo systemctl enable ssh
* sudo systemctl start ssh
* sudo systemctl status ssh
* sudo systemctl restart ssh
* Looks like:
<img width="932" height="674" alt="image" src="https://github.com/user-attachments/assets/ad8a44ff-d928-416a-b2a3-65390cada205" />



### Create DNS records for docker01-daniel
* Go to mgmt01-daniel --> Server Manager --> DNS Manager --> Forward Lookup Zone
* New 'A' Host:
<img width="753" height="524" alt="image" src="https://github.com/user-attachments/assets/839c580d-2ed2-4908-8c94-83d558c6a4b0" />

* Reload the Forward and Reverse Lookups show it shows **static**


### Join docker01-danielto the domain
* Back on docker01-daniel VM
* sudo apt-get update
* sudo apt install realmd
* realm discover daniel.local
* Looks like:
<img width="806" height="803" alt="image" src="https://github.com/user-attachments/assets/b02aedbd-bb99-4cdd-b432-4fe48dec8478" />

* sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
* sudo realm join daniel.local
* realm list
* Looks like:
<img width="451" height="307" alt="image" src="https://github.com/user-attachments/assets/e6e3b38a-82e4-46f3-a0f9-a96f7dea89e2" />

### Deliverable 1. Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address). Elevate to root using sudo -i and within the session, ping champlain.edu.
* Back on mgmt01-daniel --> Powershell --> **ssh daniel@docker01-daniel**
* Looks like: 
<img width="244" height="41" alt="image" src="https://github.com/user-attachments/assets/e8885751-80ab-4acc-9767-7173b1b2c491" />
* 
<img width="711" height="512" alt="image" src="https://github.com/user-attachments/assets/114ff29e-3ab2-48d7-8177-d41b86f90041" />


### Install Docker 
##### Link Steps (1-3): https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

* Back on docker01-daniel

##### First, update your existing list of packages:

* sudo apt update

##### Next, install a few prerequisite packages which let apt use packages over HTTPS:

* sudo apt install ca-certificates curl gnupg

##### Then add the GPG key for the official Docker repository to your system using the modern keyring method:

* sudo install -m 0755 -d /etc/apt/keyrings
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
* sudo chmod a+r /etc/apt/keyrings/docker.gpg

##### Add the Docker repository to APT sources. This command automatically detects your Ubuntu version:

* echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

##### Update the package database with the Docker packages from the newly added repo:

* sudo apt update

##### Verify that you are about to install from the Docker repository instead of the default Ubuntu repository:

* apt-cache policy docker-ce

##### You’ll see output indicating that Docker is available from the Docker repository. The version number will vary, but you should see the Docker repository URL in the output.

##### Finally, install Docker:

* sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

##### Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running:

* sudo systemctl status docker

### Deliverable 2.  Confirm the Docker Service is running and provide a screenshot similar to the one below:
* On docker01-daniel it Looks like:
<img width="911" height="257" alt="image" src="https://github.com/user-attachments/assets/08f7b311-12b0-40bb-83d3-3e02107af0d8" />

* On mgmt01-daniel (using ssh) it Looks like:
<img width="1063" height="555" alt="image" src="https://github.com/user-attachments/assets/415b54b1-efee-4857-a6f6-86c9735d3411" />

### Deliverable 3. Confirm that your sudo user can access and print out version information
* sudo docker version
* Looks like: 
<img width="1064" height="556" alt="image" src="https://github.com/user-attachments/assets/9b069618-f15b-4a92-bbe1-d4764e6f8fd9" />

### Deliverable 4.  After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened?
* sudo docker run hello-world
* Looks like:
<img width="1064" height="554" alt="image" src="https://github.com/user-attachments/assets/87337f72-b77f-4eaa-9425-44d5618b66cb" />

### Installing Docker Compose
Link to steps: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04

##### The following command downloads the release and saves the executable to /usr/local/bin/docker-compose, making it globally accessible:

* sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

##### Set executable permissions for the docker-compose command:
* sudo chmod +x /usr/local/bin/docker-compose

##### Verify the installation:

* docker-compose --version
* Outputs: 
<img width="1062" height="556" alt="image" src="https://github.com/user-attachments/assets/78b6c403-79d7-41ee-a1b8-383738bde96b" />

### Deliverable 5.  Provide a screenshot similar to the one below that shows the docker-compose version.
* Looks like: <img width="1062" height="556" alt="image" src="https://github.com/user-attachments/assets/78b6c403-79d7-41ee-a1b8-383738bde96b" />

### Hello SYS265
The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS265 SNOWY DAYS '' before deleting the container.

* docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS"

### Deliverable 6. Provide a screenshot similar to the one below showing your "Hello Message"
* Looks like:
<img width="1064" height="556" alt="image" src="https://github.com/user-attachments/assets/4c41f33b-46e3-4ad7-944e-a0a9242b524f" />

* Listing docker images: 
<img width="1064" height="107" alt="image" src="https://github.com/user-attachments/assets/21dc7d58-aaf2-4960-aaa9-13ecfc30f8a1" />


### Docker Arch Linux Container - do the following commands:
Print out the current version of Ubuntu on docker01
* cat /etc/lsb-release
Print out the current version of docker01's linux kernel
* echo "Current Kernal is: $(uname -a)"
Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.

Print out the kernel being used by the Ubuntu container.
* sudo docker run -it archlinux /bin/uname -a



### Deliverable 7.  Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?
* All of this looks like:
<img width="1090" height="217" alt="image" src="https://github.com/user-attachments/assets/adfe5a43-0f67-448e-ac2e-e758248bead0" />

##### What's going on is, containers share the host's kernel.  Unlike virtual machines, Docker containers do not have their own separate kernel; instead, they run as isolated processes on the host system and use the host's kernel directly.  In this case, I'm running an Arch Linux container (archlinux image) on an Ubuntu 24.04 host system.  Even though the container provides an Arch Linux userspace (different package manager, libraries, utilities, etc.), it's still using the Ubuntu host's kernel (6.8.0-35-generic #35-Ubuntu).


### Docker Web Application
The following command will pull down the image, application and dependencies associated with a simple python web application.

* sudo docker run -d -P docker/getting-started
* Looks like:
<img width="1085" height="356" alt="image" src="https://github.com/user-attachments/assets/415e02c2-ada8-48e9-8339-5d7ca3ac080c" />


### Deliverable 8.  Research the docker run command.  What does the -d and -P mean?
* The docker run command runs a command in a new container which will pull and start the container.  -d stands for --detach and it runs the container in the background (detached mode) instead of attaching my terminal to it.  -P stands for “publish all exposed ports” and it automatically maps all exposed ports from the container to random available ports on the host machine.
* Research: 
<img width="725" height="1091" alt="image" src="https://github.com/user-attachments/assets/d2378e9d-0c22-437b-ab3a-593f6d06121a" />


### Docker Networking
* sudo docker ps
* We will call this PortX and it Looks like:
<img width="1067" height="128" alt="image" src="https://github.com/user-attachments/assets/4a1dcbd2-13c4-4adb-94fe-16c131895a9e" />


**Docker has configured packet forwarding on your base OS.  Traffic destined to host PortX/tcp will be sent to the containerized application listening on 80/tcp.  You will need to allow the port (32768/tcp in this case) that shows up in docker ps through your firewalld.**

### Allow Port 32768
So back on docker01 VM execute the following commands:

* sudo ufw allow 32768/tcp

Check UFW Status
* sudo ufw status

Enable UFW (if not already enabled)
* sudo ufw enable

Check if Port is Allowed
* sudo ufw status | grep 32768
* Looks like:
<img width="743" height="230" alt="image" src="https://github.com/user-attachments/assets/821b7595-0888-451b-b369-97f6a6d9ba03" />



##### Differences between firewalld and ufw:<img width="1348" height="792" alt="image" src="https://github.com/user-attachments/assets/1c6eb90a-189f-4651-9ea4-f829ae869829" />


### Deliverable 9.  Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)
* Back on mgmt01-daniel
* Looks like:
<img width="350" height="702" alt="image" src="https://github.com/user-attachments/assets/163e24b8-64c8-4107-8f4a-6720d88e1f46" />

stop the testapp and ssh back to docker01 via mgmt01:

* sudo docker ps
* sudo docker stop interesting_hofstadter
* sudo docker ps
* Looks like:
<img width="1062" height="557" alt="image" src="https://github.com/user-attachments/assets/b6cd3185-432c-40d4-9ae3-fa8927fe2d3f" />

### Dockerized Wordpress
In this example, we will use a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.

##### Docker Compose vs Docker

##### A Dockerfile is a text document with a series of commands used to build a docker images. Docker compose is a tool for defining and running multi-container applications.

##### Docker run is entirely command line based, while docker-compose reads configuration data from a YAML file, and docker run can only start one container at a time, while docker compose will configure and run multiple.

##### Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new wordpress image.  Tip: There are plenty of related sites to achieve this.

<img width="1250" height="177" alt="image" src="https://github.com/user-attachments/assets/50581591-53b5-4464-8c2d-f84ab2f299a4" />

Make a project directory back on mgmt01 using ssh:
* mkdir WordPressProject
* ls
* cd WordPressProject
* Looks like:
<img width="441" height="110" alt="image" src="https://github.com/user-attachments/assets/7e95b581-9193-4755-8fe2-b5f524bbed61" />

* sudo nano docker-compose.yml
* Won't work without **copy/paste** yet so don't save the file

## Before creating and editing the file i need to enable **copy/paste**:
* Edit the terminal properties --> Right click:
<img width="697" height="352" alt="image" src="https://github.com/user-attachments/assets/36ae4452-fc73-4c4d-bc95-f444a34d2510" />

* Check this box:
<img width="434" height="547" alt="image" src="https://github.com/user-attachments/assets/610193bc-640e-4bc3-b27d-d3dd8c6e56d7" />


### Now:
* sudo nano docker-compose.yml
* Paste the code from this link: https://github.com/docker/awesome-compose/blob/master/wordpress-mysql/compose.yaml
* right click inisde nano:
<img width="1083" height="567" alt="image" src="https://github.com/user-attachments/assets/9b42ecec-45aa-45e8-b4d3-b9e3e983839b" />

* Ensure the contents were saved: **cat docker-compose.yml**
* Looks like:
<img width="1083" height="569" alt="image" src="https://github.com/user-attachments/assets/3cd66c59-8d99-49aa-b5b9-433f9d2a09c1" />

* sudo docker-compose up -d
* Output:
<img width="750" height="93" alt="image" src="https://github.com/user-attachments/assets/2f37713a-6e0f-45a6-8dfe-3b639c7a641c" />

* sudo docker ps
* Output:
<img width="1089" height="144" alt="image" src="https://github.com/user-attachments/assets/036858fc-46bf-4d46-ad0c-be0437ae3fa2" />

### Successful Connection to WordPress Via browser!
* Looks like:
<img width="1416" height="881" alt="image" src="https://github.com/user-attachments/assets/be19e806-acd6-4d10-aaae-fb9cd5f4cc68" />

* Installing Wordpress:
<img width="1003" height="883" alt="image" src="https://github.com/user-attachments/assets/9e058f62-0f26-4315-8a3c-b32e5748afe4" />


### Deliverable 10.  Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.

Post uploaded to Wordpress:
<img width="1415" height="885" alt="image" src="https://github.com/user-attachments/assets/6bdc6264-e262-45ef-9c30-def7bef6f267" />
