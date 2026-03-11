# Objectives: 
## Setup GPO
## Deploy Application

### Prepare an OU, User & Workstation
1. Before we get into configuring a Group Policy Object (GPO) within Active Directory (AD), let’s set the AD stage to deploy a software package. Via AD Users & Computers, create a “Test OU”.
2. On mgmt01-daniel navigate to server manager --> Tools --> Active Directory Users & Computers
3. Looks like:
<img width="834" height="586" alt="image" src="https://github.com/user-attachments/assets/23701b56-8028-4efa-93b6-ae3289d87ed9" />
<img width="485" height="418" alt="image" src="https://github.com/user-attachments/assets/51d1f82c-5a2a-4983-ba0e-f8f17c3361d9" />

### Use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.
1. ssh into ad01-daniel via mgmt01-daniel and add Software Deploy OU
* Looks like:
<img width="1355" height="320" alt="image" src="https://github.com/user-attachments/assets/5aec22bd-301b-4ced-a2ac-f08ce4ff4d6b" />

2. Move WKS01 and my regular named account into Software Deploy
* Adding wks01 Looks like:
<img width="1352" height="276" alt="image" src="https://github.com/user-attachments/assets/e6a725aa-eb45-42d0-99c4-0e0f25deebaa" />

* Adding named account Looks like:
<img width="1352" height="229" alt="image" src="https://github.com/user-attachments/assets/6b65546a-0999-4de1-a4f4-8c515fc1fad5" />

* Deleting the Test OU looks like:
<img width="1354" height="344" alt="image" src="https://github.com/user-attachments/assets/2c2e7553-f533-4490-85a4-504e14493a47" />

### Deploying Software via GPO
##### One popular GPO feature is deploying software across an AD domain.
##### On MGMT01, download the current Putty x64-bit Windows Installer Package.
* I already have Putty on mgmt01 so i can skip this step
##### Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly
1. Install File and Storage services
* Navigate to Server Manager on mgmt --> Manage --> Add roles and features
* Looks like: <img width="639" height="357" alt="image" src="https://github.com/user-attachments/assets/c8fb8647-9a20-4f8d-bbf5-3122fefd3bfe" />

2. Create the share on mgmt01
* On Server Manager navigate to File and Storage Services --> Shares
* Right-click --> New Share
* SMB Share - Quick
* Share Location: Choose server mgmt01-daniel
* Share Name: Software
* do the default for everything else
* place Puttys .msi into the Share via the file explorer:
<img width="793" height="359" alt="image" src="https://github.com/user-attachments/assets/77b48322-3ee3-4783-a53a-75b415848393" />

### Access the share via **wks01-daniel**
1. Navigate to wks01
2. In Windows Search: Type and Open the **Run** system
3. Type:
<img width="441" height="227" alt="image" src="https://github.com/user-attachments/assets/2cc65751-089f-404f-b5b1-27e8b30fa1f4" />

* Looks like:
<img width="865" height="585" alt="image" src="https://github.com/user-attachments/assets/10954f1f-e96f-4055-840e-bb014d106f9e" />

### Create new GPO named "Deploy SW"
1. Install Group Policy Management on mgmt01-daniel via Add Roles and Features
2. Already installed on my system:
<img width="604" height="403" alt="image" src="https://github.com/user-attachments/assets/8b925665-018d-4ee8-9f6b-72c505fbb17e" />

3. Create a new GPO named Deploy SW within the Software Deploy OU
* Tools --> Group Policy Management (GPO)
* Looks like:
<img width="704" height="389" alt="image" src="https://github.com/user-attachments/assets/97264404-a063-467e-b801-830894278675" />

4. Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy
* Right click the new GPO I created --> Edit --> Computer Configuration --> Policies --> Software Settings --> Software Installation
* Create a new package --> In the search bar of File Explorer Type: **\\mgmt01-daniel\Software:**
<img width="874" height="222" alt="image" src="https://github.com/user-attachments/assets/111e711f-153f-4563-8a79-bb120b85f726" />

5. With the new GPO setting
* On wks01 run: **gpupdate /force**
* Allow the restart when prompted
* Sign back into wks01-daniel and you should see putty installed:
<img width="1342" height="888" alt="image" src="https://github.com/user-attachments/assets/45597460-1a01-4d2f-9b59-01ffb2db2df9" />

6. Use Event Viewer to observe the installation
* Open Event Viewer
* Open Windows Logs Folder --> System --> Look through Source: Application Management Group Policy:
<img width="1416" height="805" alt="image" src="https://github.com/user-attachments/assets/e109fc52-5ce0-4e3a-80ef-5731e014b25d" />

7. Use Powershell to display the single System information event log from source Application Management Group Policy
* Looks like: <img width="1397" height="190" alt="image" src="https://github.com/user-attachments/assets/1e9da0b0-830f-4fee-87c2-7e8cdc073581" />





