### Creating the OU structure on dc01
1. Creating Organizational Unit Commmands:
* <img width="947" height="91" alt="image" src="https://github.com/user-attachments/assets/8e550588-6da9-421e-ac33-61264d9eb152" />

2. On mgmt01 using Active Directory Users and Computers drag wks01 and wks02 from Computers into its new OU: Workstations
* <img width="655" height="339" alt="image" src="https://github.com/user-attachments/assets/e0082f8c-4830-48f7-bced-ece3151c68cb" />

### Creating the GPO for Remote Desktop between Workstations
1. <img width="833" height="587" alt="image" src="https://github.com/user-attachments/assets/9f81a932-d626-4326-b67c-e61862585c4c" />
2. Edit the GPO
3. Navigate to and **enable** Allow users to connect remotely by using Remote Desktop Services:
* Computer Configuration \ Policies \ Administrative Templates \ Windows Components \ Remote Desktop Services \ Remote Desktop Session Host \ Connections
* Looks like: <img width="758" height="703" alt="image" src="https://github.com/user-attachments/assets/a136c8c9-63f5-4429-a5bd-514a26bdd2e1" />
* Full screen: 
<img width="1172" height="415" alt="image" src="https://github.com/user-attachments/assets/951b5372-c972-4060-8fbe-2d744e957ec7" />
4. Navigate to and **enable** Require user authentication for remote connections by using Network Level Authentication:
* Computer Configuration \ Administrative Templates \ Windows Components \ Remote Desktop Services \ Remote Desktop Session Host \ Security
* Looks like:
<img width="760" height="704" alt="image" src="https://github.com/user-attachments/assets/cb2667c2-e7f8-4bae-a025-4986484aadc2" />

### Opening the Firewall for Remote Desktop
1. Edit the Inbound Firewall rules:
* Computer Configuration \ Policies \ Windows Settings \ Security Settings \ Windows Defender Firewall with Advanced Security \ Windows Defender Firewall with Advanced Security \ Inbound Rules
* <img width="892" height="708" alt="image" src="https://github.com/user-attachments/assets/1d08389d-c59e-4800-9451-ad7531efbf8f" />

* Right-click \ New Rule \ Predefined: Remote Desktop \ Check all rules \ Allow the connection
* <img width="790" height="772" alt="image" src="https://github.com/user-attachments/assets/bca32314-1bc9-4e7e-8fa2-f12633a12b31" />
* <img width="791" height="641" alt="image" src="https://github.com/user-attachments/assets/86029f08-5e00-4fca-a90e-7026ea97c5ef" />

### Allow Remote Desktop user rights
1. Navigate to:
* Computer Configuration \ Policies \ Windows Settings \ Security Settings \ Local Policies \ User Rights Assignment \ Allow log on through Remote Desktop Services
\ Add User or Group
* Add the GPO I made earlier
* Looks like:
<img width="461" height="561" alt="image" src="https://github.com/user-attachments/assets/fd3da4c4-f7b1-41e7-9951-4f00a7eec382" />

### Updating wks01 and wks02
1. Force update on both Workstations via PowerShell:
* gpupdate /force
2. Wks01: <img width="575" height="307" alt="image" src="https://github.com/user-attachments/assets/1d27cf93-ecc5-4c65-8547-1e3e97b995f2" />
3. Wks02: <img width="530" height="232" alt="image" src="https://github.com/user-attachments/assets/3eefc929-a56b-461f-8728-98a4ef742328" />

### Testing:
1. From wks01, open Remote Desktop Connection to connect to wks02-groupB
2. Type this:
<img width="450" height="537" alt="image" src="https://github.com/user-attachments/assets/8b313efa-fe39-4d52-93b9-63ff9a8d3f5b" />



# move everyhting below this point above testing

### Enable the firewall rules manually on wks02
1. Open PowerShell as an Administrator
2. Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
3. Get-NetFirewallRule -DisplayGroup "Remote Desktop" | Select DisplayName, Enabled
4. Looks like:
<img width="942" height="425" alt="image" src="https://github.com/user-attachments/assets/39c7a918-5848-482b-aadf-e79b0e5abccb" />

5. Verify my GPO name is present:
* gpresult /r /scope:computer
* Looks like:
<img width="672" height="260" alt="image" src="https://github.com/user-attachments/assets/0070f232-c6b3-4ab5-90bc-8f68da6d5e12" />


### Enable the firewall rules manually on wks01
1. Open PowerShell as an Administrator
2. Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
3. Get-NetFirewallRule -DisplayGroup "Remote Desktop" | Select DisplayName, Enabled
4. Looks like:
<img width="1082" height="565" alt="image" src="https://github.com/user-attachments/assets/e4d2f467-b062-4034-a31d-e78b2a139362" />




