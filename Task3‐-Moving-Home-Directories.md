### Create the SMB shares on dfs1-groupB via Powershell from mgmt01
1. In Administrator Powershell on mgmt01
2. Type:
````
$cred = Get-Credential
````

3. Input Credentials
* Username: GROUPB\final-adm (NetBIOS format)
* Password: groupBsec265

4. Type:
````
Test-WSMan -ComputerName dfs01-groupB.groupb.local -Credential $cred -Authentication Default
````

5. Looks like:
<img width="1080" height="439" alt="image" src="https://github.com/user-attachments/assets/51a92799-52b9-467e-bfcf-4ff645fd3eb6" />



### Creating the folder structures and shares on dfs01

1. Picture of script:
<img width="1980" height="1292" alt="image" src="https://github.com/user-attachments/assets/41e1aa34-c262-4f68-beaf-8f838a36dcf5" />


2. Picture of script output:
<img width="1953" height="1626" alt="image" src="https://github.com/user-attachments/assets/88ee5414-3de1-4076-82a2-a0ab6454e264" />



3. Verify the path from mgmt01:
<img width="607" height="106" alt="image" src="https://github.com/user-attachments/assets/e6728d0c-677c-4b41-97fa-327452354bf8" />


### Creating the **Folder Redirection GPO**
1. Open Group Policy Management
* Navigate to Group Policy Objects
* Create a new GPO
2. Name of GPO: **Workstations-DFS**
* Looks like:
<img width="833" height="586" alt="image" src="https://github.com/user-attachments/assets/adc8724f-8f93-487e-bf40-6635c5dacf99" />

3. Right click the new GPO to edit
4. Navigate to:
````
User Configuration \ Policies \ Windows Settings \ Folder Redirection
````


5. **Desktop Properties:**

Target:
<img width="440" height="505" alt="image" src="https://github.com/user-attachments/assets/8492b5cc-3dbc-48a3-b856-be116c08fd0f" />


Settings:
<img width="442" height="505" alt="image" src="https://github.com/user-attachments/assets/1f5d627c-9182-4b2c-9d5d-f84e664330b2" />


6. **Documents Properties:**

Target:
<img width="442" height="504" alt="image" src="https://github.com/user-attachments/assets/ac939bd8-7a6a-4052-9129-1446c9a00303" />


Settings:
<img width="442" height="503" alt="image" src="https://github.com/user-attachments/assets/8df2842e-01ad-4d12-a4cf-9e050e7498c4" />

7. **Downloads Properties:**

Target:
<img width="443" height="503" alt="image" src="https://github.com/user-attachments/assets/393655ce-3584-4f0e-9606-833b17c97a16" />


Settings:
<img width="443" height="505" alt="image" src="https://github.com/user-attachments/assets/7868b7a6-0505-4e24-99cb-b01fb4bff286" />


8. **Pictures Properties:**

Target:
<img width="443" height="506" alt="image" src="https://github.com/user-attachments/assets/c95c1a05-2f50-4180-964c-92f124748acc" />


Settings:
<img width="445" height="510" alt="image" src="https://github.com/user-attachments/assets/dce01d61-9938-4052-adc9-fac0588ad53a" />

9. Navigate to:
````
User Configuration \ Preferences \ Windows Settings \ Drive Maps
````


10. Drive Maps:
<img width="875" height="644" alt="image" src="https://github.com/user-attachments/assets/d3abb156-e0fb-4d97-a8fd-19ee0a66f6c8" />

11. New Mapped Drive:

* General Tab:
<img width="442" height="502" alt="image" src="https://github.com/user-attachments/assets/2242c872-e594-4792-9dde-8c6ac4e46542" />

* Common Tab:
<img width="440" height="506" alt="image" src="https://github.com/user-attachments/assets/5595124d-cb93-4ffe-8ec9-16c77d1d0bcf" />


### Verify Authenticated Users has Read + Apply group Policy
1. Navigate to the new GPO: **Workstations-DFS**
2. Select **Delegations tab** then **Advanced**
3. Looks like:
<img width="404" height="498" alt="image" src="https://github.com/user-attachments/assets/cc57098c-985a-4d17-a2a9-e221fc3194e2" />

### Link the GPO
1. Right click the **Workstations** Organizational Unit (OU)
2. **Link an Existing GPO**
3. **Workstations-DFS**
4. Looks like:
<img width="833" height="264" alt="image" src="https://github.com/user-attachments/assets/646d6f32-91de-49ec-84bf-0de60385d63f" />


1. Remote Desktop into wks01-groupB via mgmt01
2. Open PowerShell as admin → gpupdate /force
3. Sign out of wks01
4. RDP into wks02-groupB as final-adm
5. Open PowerShell as admin → gpupdate /force
6. Sign out of wks02


### Verify on wks02 PowerShell (NOT Administrator PowerShell)

Looks like:
<img width="2567" height="641" alt="image" src="https://github.com/user-attachments/assets/a40f786f-78b1-44cf-9d0d-83aa456ec789" />


### Create the user's home folder on mgmt01

Script:
<img width="1003" height="156" alt="image" src="https://github.com/user-attachments/assets/4c765f58-f1c7-4038-acab-195177333486" />


Output:
<img width="1082" height="517" alt="image" src="https://github.com/user-attachments/assets/c850ae69-9aa0-493f-b909-171a4430e825" />

### Force the Drive Map to run
1. RDP into wks02
2. Open Powershell (Non-Admin)
3. Type:
````
gpupdate /force /target:user
````

4. Ensure **gpupdate /force** on wks01 and wks02
5. Log back out & Log back in

### Verify on wks02 via non-Administrator PowerShell

1. Command:
````
Get-PSDrive H
````

<img width="1221" height="229" alt="image" src="https://github.com/user-attachments/assets/e83bf447-940d-41d2-8fef-a15368344a20" />

2. Alternate view via File Explorer:
<img width="775" height="619" alt="image" src="https://github.com/user-attachments/assets/d1056991-3ec1-4021-8bdc-25812626ff4d" />

3. Test on wks02
4. Create a **.txt** file:
<img width="2592" height="1528" alt="image" src="https://github.com/user-attachments/assets/463f4a1b-564e-47fc-85ae-544033ef6ba8" />

5. Sign out of wks02
6. RDP into wks01 as final-adm
7. **test-from-wks02.txt** appears on wks01's Desktop = **Task complete**

8. Proof:
<img width="2600" height="1626" alt="image" src="https://github.com/user-attachments/assets/4312ca83-69aa-46be-954d-ca06e3f9cacf" />
