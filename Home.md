## Welcome to the SYS265-System-Admin.-Network-Services-II---Spring-2026 wiki!

##### Refer to SYS255 Tech Journal: https://github.com/229300/DS--SYS255-Tech-Journal/wiki/SYS255%E2%80%90Lab01

1. On Proxmox Navigate to Firewall (fw01-daniel.scott) --> Hardware

* Add --> Network Device --> Make sure net0 is connected to the WAN (for this class) and net1 is connected to LAN

**Say no to VLANs, Do Not use DHCP, Only WAN has Upstream in LAN I'm the upstream, 24 bit subnet mask, No IPv6, Use the gateway as your IPv4 name server**

Where it says- **Enter an option:**

2. Press 1 for naming WAN - vtnet0 and LAN - vtnet1

3. Press 2 --> Press 1 for WAN --> Type WAN IP Address (in this case): 10.0.17.144 --> Subnet Mask: 24

4. Prompted for an IPv4 Upstream gateway address but only for WAN, so (in this case): 10.0.17.2

5. Press 2 --> Press 2 for LAN --> Type LAN IP Address (in this case): 10.0.5.2 --> Subnet Mask: 24

Should look like: 
<img width="508" height="282" alt="{CC6FA397-237E-47B8-91FE-00097CD4CC64}" src="https://github.com/user-attachments/assets/fa25370d-6649-41f3-ab55-897e7e5ff7a1" />

6. Type 8 to enter the shell

ping -c 1 champlain.edu --> exit to leave shell mode

## On wks01-daniel.scott
<img width="625" height="108" alt="{7F0E3A04-9198-48AF-B0A0-64A3FF371F37}" src="https://github.com/user-attachments/assets/958800bc-7029-4fd4-8686-b36571bb18d4" />

In Windows Search:

* type lusrmgr.msc

* Under Administrator --> Navigate to New User

* Username and Fullname --> daniel.scott-loc

* Description = New Local Admin Acct --> Password never expires

* Right click account I just made --> Properties --> Members of --> Add --> In object names type: Administrators --> Check names --> Apply

Should look like: 
<img width="458" height="253" alt="{20F6CE2D-404F-41BA-B206-4221A23A78B5}" src="https://github.com/user-attachments/assets/0b57b81c-6a01-4595-a751-e1c409ad4f66" />


* Logout then log back in



