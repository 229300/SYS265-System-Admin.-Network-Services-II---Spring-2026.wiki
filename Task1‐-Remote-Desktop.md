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

4. Navigate to and **Disable** Require user authentication for remote connections by using Network Level Authentication:

* Computer Configuration \ Administrative Templates \ Windows Components \ Remote Desktop Services \ Remote Desktop Session Host \ Security

* Looks like:<img width="761" height="420" alt="image" src="https://github.com/user-attachments/assets/dee6cf98-6242-4354-969b-2af63fe31bb7" />
5. Navigate to and **Enable** Require use of specific security layer for remote (RDP) connections:
* Looks like:<img width="732" height="399" alt="image" src="https://github.com/user-attachments/assets/6d251a1d-284e-4373-b6c5-5ca78698fbae" />

* Full screen:<img width="1190" height="390" alt="image" src="https://github.com/user-attachments/assets/50c3cda9-55b5-482f-9dd2-d46be96b19cf" />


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
<img width="448" height="269" alt="image" src="https://github.com/user-attachments/assets/3397847e-8ec7-4459-96ed-3ced53732290" />

3. Proof:<img width="1417" height="889" alt="image" src="https://github.com/user-attachments/assets/ff7f3219-2d29-43fe-9357-0380af5d9d9f" />