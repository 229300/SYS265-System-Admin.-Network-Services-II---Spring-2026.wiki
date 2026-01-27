## Welcome to the SYS265 wiki!

##### Refer to SYS255 Tech Journal: https://github.com/229300/DS--SYS255-Tech-Journal/wiki/SYS255%E2%80%90Lab01

1. On Proxmox Navigate to Firewall (fw01-daniel.scott) --> Hardware

* Add --> Network Device --> Make sure net0 is connected to the WAN (for this class) and net1 is connected to LAN

**Say no to VLANs, Do Not use DHCP, Only WAN has Upstream in LAN I'm the upstream, 24 bit subnet mask, No IPv6, Use the gateway as your IPv4 name server**

Where it says- **Enter an option:**

2. Press 1 for naming WAN - vtnet0 and LAN - vtnet1

3. Press 2 --> Press 1 for WAN --> Type WAN IP Address (in this case): 10.0.17.114 --> Subnet Mask: 24

4. Prompted for an IPv4 Upstream gateway address but only for WAN, so (in this case): 10.0.17.2

5. Press 2 --> Press 2 for LAN --> Type LAN IP Address (in this case): 10.0.5.2 --> Subnet Mask: 24

Should look like: 
<img width="508" height="282" alt="{CC6FA397-237E-47B8-91FE-00097CD4CC64}" src="https://github.com/user-attachments/assets/fa25370d-6649-41f3-ab55-897e7e5ff7a1" />

6. Type 8 to enter the shell

ping -c 1 champlain.edu --> exit to leave shell mode

## On wks01-daniel.scott
<img width="625" height="108" alt="{7F0E3A04-9198-48AF-B0A0-64A3FF371F37}" src="https://github.com/user-attachments/assets/958800bc-7029-4fd4-8686-b36571bb18d4" />

In Windows Search:

Open Account System Settings

* type lusrmgr.msc

* Under Administrator --> Navigate to New User

* Username and Fullname --> daniel.scott-loc

* Description = New Local Admin Acct --> Password never expires

* Right click account I just made --> Properties --> Members of --> Add --> In object names type: Administrators --> Check names --> Apply

Should look like: 
<img width="458" height="253" alt="{20F6CE2D-404F-41BA-B206-4221A23A78B5}" src="https://github.com/user-attachments/assets/0b57b81c-6a01-4595-a751-e1c409ad4f66" />


* Logout then log back in

Adjust your privacy settings by turning everything off when prompted


***

## To change hostname

* ##### Open File Explorer --> Right-click on “This PC” --> Click “Properties” --> Click on “Rename this PC” --> Then type: wks01-daniel

OR

* ##### Settings --> System --> About --> Rename this PC
***


Navigate to Network & Internet --> Advanced Network Settings --> Network Adaptors under Ethernet --> Click "Edit" More adapter options

Should look like before completion: 
<img width="404" height="459" alt="{0C5B1D18-7B28-474F-9192-9FF61CEC3DA0}" src="https://github.com/user-attachments/assets/b7689067-e8e9-4c4a-921d-071b76ef7f77" />

Select Use the following IP address (to be able to input info):

IP address = 10.0.5.100

Subnet Mask = 255.255.255.0

Default Gateway = 10.0.5.2

Preferred DNS Server = 10.0.5.2 --> Select OK

When completed: 
<img width="444" height="503" alt="image" src="https://github.com/user-attachments/assets/9cfff7f3-fbca-40c8-9b57-d55bf10d1291" />


## fw01 gui configuration on wks01-daniel.scott VM
* Navigate to https://10.0.5.2 and login using 

Username: admin / Password: pfsense

* Next --> Next --> Hostname: fw01-daniel
* Domain: daniel.local
* Primary DNS Server: 8.8.8.8
* Secondary DNS Server (not needed apparently but stil): 1.1.1.1
* Time Server Info = Next
* Configure WAN Interface --> Input Upstream Gateway --> Scroll down to Block RFC1918 Networks and uncheck it
* Set Admin WebGUI Password --> Next --> Finish


***
* Hostname, whoami, ipconfig /all commands: 
<img width="892" height="694" alt="image" src="https://github.com/user-attachments/assets/d71e0e12-8a4f-4d6c-888a-3a34a2c72626" />
***

## If you need to change the fw01 gui configuration --> Login to pfsense --> Username: admin --> Password: I set this earlier --> Select System --> Setup Wizard



According to teacher: **Your Windows 10 system, WKS01, should be able to ping your LAN's default gateway 10.0.5.2 and resolve and ping google.com**

Success:
<img width="602" height="534" alt="image" src="https://github.com/user-attachments/assets/0a160bf6-8415-465f-81e5-d1c4f325a6f9" />

Extra commands to limit to one ping: 
* ping -n 1 10.0.5.2
* ping -n 1 champlain.edu

# I had an issue couldn't ping 8.8.8.8 and champlain.edu
Hopeful fix:

* <img width="1346" height="403" alt="image" src="https://github.com/user-attachments/assets/ad4c3f38-0c45-4f2d-a98a-bf75ed3b4e5e" />

* That's literally all I had to do I can now ping google and champlain

Screenshot of successful champlain.edu load and google.com ping:
<img width="1416" height="870" alt="image" src="https://github.com/user-attachments/assets/22797f76-3599-421c-bd12-3012b9fd9db7" />

# On ad01

##### Go to Hardware and hookup network device to the LAN
* Enter the password: Ch@mpl@1n!25
* Change the password
* Type the base password --> select Tab to set the new password: (In Phone Notes)
* Select 8 to change network settings --> Select Index 1
* To Set network adaptor settings --> Type s to set static IP address
* Enter static IP address: 10.0.5.5
* Enter subnet mask (Blank=255.255.255.0): 255.255.255.0 (I type it just to be safe)
* Enter default gateway: 10.0.5.2

* Select 8 to change network settings --> Select Index 1
* To set DNS servers select 2
* Enter the new preferred DNS server: 10.0.5.2
* There is no alternative DNS server at this time

* Select 6 to Install updates
* Select an update category: 1
* After waiting a bit type: A
# I waited a while then hit enter / don't know if the enter was necessary to trigger the installation to stop but thats what i did this go around.

##### Fun fact: How to change the background like the teacher
##### Select 15 in sconfig to access the Powershell command line terminal
##### Type: $HOST.UI.RawUI.BackgroundColor = "DarkBlue"

### Teacher note In previous courses, you have relied on the GUI to install AD.  This time, we will use powershell.  On AD01, invoke Powershell and use the CLI to install Active Directory and create a new Forest with a Domain Name of daniel.local

* Select 15 to invoke Powershell
* 1. First command:
<img width="1233" height="389" alt="image" src="https://github.com/user-attachments/assets/b89bf9e2-ca3b-44d6-abbc-9a723f52f83a" />
* Mine during the process of the first command looks like:
<img width="1095" height="574" alt="image" src="https://github.com/user-attachments/assets/7da183a9-41e9-42a3-96ab-ffd30253438a" />
* Mine during the success of the first command looks like:
<img width="1091" height="575" alt="image" src="https://github.com/user-attachments/assets/f5e8ce86-b8e0-4b98-b976-b297a5a39ca8" />
* 2. <img width="1278" height="445" alt="image" src="https://github.com/user-attachments/assets/c677f668-7089-4c27-9a58-88e58a394631" />
* Select Yes:<img width="1099" height="491" alt="image" src="https://github.com/user-attachments/assets/fd8afa5a-27df-466a-8c79-0cac76d756ba" />
* whoami command:
<img width="613" height="137" alt="image" src="https://github.com/user-attachments/assets/675987b6-87ec-4ec7-a53a-e7920e18c4d7" />

# Configure MGMT VM
Network adaptor should be created and connected to my LAN

* To get into mgmt01 VM: Fail the password until it prompts you to create your own
* Password: (IN Phone notes) 
* Navigate to command prompt / Type cmd in Windows search: 
* Navigate to sconfig to manually add network info: Type: sconfig
* Select 8 to change network settings --> Select Index 10 (in this case)
* Select 1 to set network adaptor address: Type s to set static IP address
* Enter static IP address: 10.0.5.10
* Enter subnet mask (Blank=255.255.255.0): 255.255.255.0 (I type it just to be safe)
* Enter default gateway: 10.0.5.2

* Select 8 to change network settings --> Select Index 10 (in this case)
* Select 2 to Set DNS Servers: It seems my mgmt01 needs to point to my ad01 IP which is 10.0.5.5

Join mgmt01 to daniel.local domain:
* Go to server manager --> Select Local server --> Select WORKGROUP --> Select Change --> Select Domain and type: daniel.local
* When prompted for credentials- Username: Administrator --> Password: (In Phone Notes)
* <img width="1416" height="890" alt="image" src="https://github.com/user-attachments/assets/ac4ca04d-0e83-4329-a5af-9e1dbf390dda" />
* Restart after joining domain
* After reboot should look like:
<img width="1416" height="904" alt="image" src="https://github.com/user-attachments/assets/a91d3249-b085-49ad-84d5-9349f5be7970" />

Adding roles and features:
* Navigate to Manage --> Select Add Roles and Features --> Next until Features
* Add the following:
<img width="985" height="649" alt="image" src="https://github.com/user-attachments/assets/5d8a9461-b377-45c0-9f61-77b89cc63bb5" />
* Proceed to Install:
<img width="869" height="621" alt="image" src="https://github.com/user-attachments/assets/229fed45-7355-4867-be81-c6b76d0ca2f5" />
* 

##### Link to how I finished the rest of the lab: https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Lab00-Routing-and-Windows
