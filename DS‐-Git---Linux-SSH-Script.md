## Install git on docker01
* Run this command on docker01
* sudo apt install git
* Looks like: 
<img width="1791" height="1431" alt="image" src="https://github.com/user-attachments/assets/10dea571-5f69-4322-8c99-0c394acd8770" />

## Git clone
* <img width="1253" height="360" alt="image" src="https://github.com/user-attachments/assets/0e6b3179-e334-4856-90cb-24cfcb0ae2af" />

## Create a directory Structure
* Install tree command:
* sudo apt install tree -y
* Looks like:
<img width="1884" height="1205" alt="image" src="https://github.com/user-attachments/assets/884fa0ea-81c5-4920-a846-cc93489f972d" />

### Change Directories to SYS265-V2
* cd SYS265-V2
* Type: tree
* Looks like:
<img width="716" height="198" alt="image" src="https://github.com/user-attachments/assets/2fc24a40-e023-475f-b118-368d7e78f3e5" />

* mkdir -p DockerProject/nginx
* touch DockerProject/docker-compose.yml
* touch DockerProject/nginx/Dockerfile
* touch DockerProject/nginx/nginx.conf
* tree
* Looks like:
<img width="1229" height="885" alt="image" src="https://github.com/user-attachments/assets/3efca54b-57d0-473d-a383-17c3237e6546" />

* cd DockerProject
* echo "docker01 configuration" >> README.md
* ls
* git add .
* git status
* Looks like:
<img width="1536" height="589" alt="image" src="https://github.com/user-attachments/assets/433c99d2-f322-4e79-b233-93a3ee0885b9" />

# Warning DO THIS BEFORE PROCEEDING
**Go to the github (in this case- SYS265-V2)**
**Go to Settings --> Scroll down to Developer Finish --> Personal Access Tokens --> Tokens (classic) --> Generate New Token --> Generate new token (classic) --> Note: SYS265-V2 --> Expiration: Whenever --> check every box except the ones with "delete" --> Generate token**

***

### Back on track now
* git config user.email daniel.scott@mymail.champlain.edu
* git config user.name 229300
* git commit -m "Added a README"
* git push

* Prompted for username and password
* Username: 229300
* Password: [Token Generated Before found in my doc]
* Looks like:
<img width="1038" height="358" alt="image" src="https://github.com/user-attachments/assets/ff1256be-a10f-4ea1-a767-22982830003e" />

### Deliverable 1:
<img width="2880" height="1626" alt="image" src="https://github.com/user-attachments/assets/cd6c5153-9429-4867-bf7d-2d877b18e16b" />


## Git Clone
* cat README.md
* rm README.md
* git checkout .
* cat README.md

### Deliverable 2:
<img width="1061" height="263" alt="image" src="https://github.com/user-attachments/assets/f8a9ee78-18c6-47f3-8647-55a72aad0247" />

## Git on Windows
**Install the 64-bit version of Git on mgmt01 using defaults**

* Navigate to mgmt01 VM
* Search "Git on Windows":
<img width="1405" height="1032" alt="image" src="https://github.com/user-attachments/assets/ae8f7f1f-3331-46f3-b7db-264e48e7e540" />

* <img width="1018" height="745" alt="image" src="https://github.com/user-attachments/assets/f08800bf-68bd-444c-bd9f-d8b30dbaf4dc" />

* Open the file and config using default settings
* Only thing I changed was adding the icon on my desktop everything else default:
<img width="1206" height="935" alt="image" src="https://github.com/user-attachments/assets/82b8478c-4048-4e6d-866f-b8df2fd1a3cc" />

* Installing:
<img width="1214" height="940" alt="image" src="https://github.com/user-attachments/assets/87d2058d-8dc2-4f03-8f62-e4d067e56078" />

* Once Open:
<img width="901" height="471" alt="image" src="https://github.com/user-attachments/assets/7a892152-88bb-4dc2-907e-92b3c204f754" />

* cd Desktop
* git clone https://github.com/229300/SYS265-V2
* Looks like:
<img width="1176" height="666" alt="image" src="https://github.com/user-attachments/assets/becfeffc-04da-4e4e-803b-aca00076e326" />

## Modify your repo
**Create a mgmt01 directory with a README.md file with some irrelevant content**

* mkdir mgmt01
* The following commands to do:
<img width="1061" height="475" alt="image" src="https://github.com/user-attachments/assets/9d6c8e29-114f-47d5-b192-f6d147d0de61" />

* git add .
* git status
* git config user.email daniel.scott@mymail.champlain.edu
* git config user.name 229300
* git commit -m "Added a README to mgmt01"
* git push
* Looks Like:
<img width="1173" height="750" alt="image" src="https://github.com/user-attachments/assets/4761ec78-8ad1-4768-bc76-63ba91c884fd" />

### Deliverable 3.
<img width="2880" height="1626" alt="image" src="https://github.com/user-attachments/assets/8623eea8-f805-41aa-b9b5-2577fc2628bc" />


## Oops! the intent was to paste the actual hostname in the README file.  Figure out the correct use of echo to make it happen
* echo $(hostname) >> README.md
* nano README.md
* Delete "hostname" keep the new input
* git add .
* git status
* git commit -m "oops"
* git push
* Looks like:
<img width="1173" height="751" alt="image" src="https://github.com/user-attachments/assets/0439bb1b-da39-4ccd-b803-cef8e2fc6b8f" />


### Deliverable 4. 
<img width="2880" height="1626" alt="image" src="https://github.com/user-attachments/assets/c9639914-7b79-4e28-976c-da44dd5242bc" />


## Git Pull
**Now the local repository on docker01 is out of sync with the online version because of the push from mgmt01 that is not reflected in the local repo on docker01.  Let's sort that out.**

* Back on docker01
* Do these commands:
<img width="1188" height="621" alt="image" src="https://github.com/user-attachments/assets/69ec2b16-fbc1-4b70-a145-66c8abdef59d" />

### Deliverable 5.
<img width="1268" height="590" alt="image" src="https://github.com/user-attachments/assets/abf62fce-cca7-447b-9804-caaf9e31b001" />

## Part 2: Hardening SSH
**You will need to install Git.  Then clone the repository to web01.**

* On web01 VM
* sudo dnf install git -y
* git clone https://github.com/229300/SYS265-V2
* Looks like:
<img width="1249" height="265" alt="image" src="https://github.com/user-attachments/assets/43cbe68d-7cb6-4d74-aa80-2cdb4dc6360a" />


**Let's organize our local repository a bit and then push the changes up to Github.  We are going to create a few directories and a shell script called secure-ssh.sh**

* Do these commands: <img width="1207" height="332" alt="image" src="https://github.com/user-attachments/assets/5f6e3c9e-2afc-47d2-86cc-af3ee90f8597" />

* **nano centos7/secure-ssh.sh**
* Type the following:
<img width="1607" height="280" alt="image" src="https://github.com/user-attachments/assets/7bcaf01d-92fa-48aa-86e0-1ca816ecaa97" />

* Do these commands:
<img width="1141" height="363" alt="image" src="https://github.com/user-attachments/assets/39c4e64d-2262-4668-9629-1e22cdcd9032" />

## Push changes to github
* Looks like: 
<img width="2880" height="1626" alt="image" src="https://github.com/user-attachments/assets/2688fa38-8f94-46af-8e88-f1472b851f44" />

### Deliverable 6.
<img width="2880" height="1626" alt="image" src="https://github.com/user-attachments/assets/4f4589fb-4443-4b9a-bc74-571ab4e816fe" />


## RSA keypair
**Create an RSA Keypair on web01, with no passphrase required.  Copy the PUBLIC key to the local repo, see the last two lines**

* Should be in linux directory
* cd public-keys/
* Do these commands:
<img width="1136" height="916" alt="image" src="https://github.com/user-attachments/assets/e50917d3-133c-4248-b183-4c53420bed48" />

* Do these commands:
<img width="1739" height="1496" alt="image" src="https://github.com/user-attachments/assets/39df039d-41c9-4008-8b75-ecd262c0994d" />

### Deliverable 7.
<img width="2880" height="1626" alt="image" src="https://github.com/user-attachments/assets/65a4da45-913a-4a6d-9e76-cd0cb31828ec" />

## Hardening Script
**On docker01, pull to synchronize your repo**

* Navigate to docker01
* Do these commands:
<img width="1174" height="618" alt="image" src="https://github.com/user-attachments/assets/b3df9951-2307-40de-bbf0-d32e1ef2ff1a" />

* Then do these commands:
<img width="1736" height="263" alt="image" src="https://github.com/user-attachments/assets/bff1f235-f893-4ba5-b870-6c2936557d65" />

* Time to test manual config web01 --> docker01
* Navigate to docker01 real quick and do these commands:
<img width="935" height="833" alt="image" src="https://github.com/user-attachments/assets/ed56b022-0406-4116-8682-7c8faef6282f" />

* Navigate to web01:
* ssh sys265@docker01-daniel

### Deliverable 8. 
<img width="1329" height="1500" alt="image" src="https://github.com/user-attachments/assets/85e8a849-256b-4434-a1d8-ad981fdf2138" />

link for help:https://chatgpt.com/?utm_source=google&utm_medium=paid_search&utm_campaign=GOOG_C_SEM_GBR_Core_CHT_BAU_ACQ_PER_MIX_ALL_NAMER_US_EN_091724&c_id=21714513245&c_agid=169187630042&c_crid=713941893301&c_kwid={keywordid}&c_ims=&c_pms=9002277&c_nw=g&c_dvc=c&gad_source=1&gad_campaignid=21714513245&gbraid=0AAAAA-I0E5fCwwoArCIzIJ5G0yNZYPmLZ&gclid=CjwKCAiAncvMBhBEEiwA9GU_fk7S3nFtwPCQK3P0mA7-R3vpixlbP9l1m_pTV8L_ZEeIw-6RbsFEXRoCs14QAvD_BwE