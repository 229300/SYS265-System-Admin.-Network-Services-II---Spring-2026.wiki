### Stage the wallpaper file on SYSVOL
1. Open File Explorer
2. In the address bar, type and enter: \\groupb.local\SYSVOL\groupb.local\
3. There should be existing folders: Policies and scripts
4. Create a new folder called **Wallpaper**
5. Save the corporate wallpaper image into the folder 
6. I named it corp.jpg
7. Final UNC path: \\groupb.local\SYSVOL\groupb.local\wallpaper\corp.jpg
 
### Verify Permissions: 
1. Ensure Authenticated Users has Read/Read & Execute
* Right-click the **corp** file I created \ Properties \ Security tab \ Authenticated Users 
* Don't change it
* Looks like:<img width="402" height="503" alt="image" src="https://github.com/user-attachments/assets/a2627c44-75e0-44a4-a7fc-0453d4581201" />

### Quick Test-Path from wks01 PowerShell
1. Type:
* Test-Path "\\groupb.local\SYSVOL\groupb.local\wallpaper\corp.jpg"
* Looks like: <img width="825" height="229" alt="image" src="https://github.com/user-attachments/assets/b97c121c-3d01-472b-a9ce-7a93d89c67a7" />

### Create the GPO on mgmt01
1. In Group Policy Management
2. Expand Forest: groupb.local \ Domains \ groupb.local \ Group Policy Objects
* Right-click \ New
* Name: Corporate-Wallpaper

### Configure the wallpaper setting
1. Edit Corporate-Wallpaper
2. Navigate to:
* User Configuration \ Policies \ Administrative Templates \ Desktop \ Desktop
3. Edit Desktop Wallpaper
* Select Enabled
* Wallpaper Name: Wallpaper Name: **\\groupb.local\SYSVOL\groupb.local\wallpaper\corp.jpg**
* Looks like:<img width="758" height="703" alt="image" src="https://github.com/user-attachments/assets/9965f04e-f396-4f48-9983-1f3ba8e8d174" />

### Enable Loopback Processing
1. Navigate to:
* Computer Configuration \ Policies \ Administrative Templates \ System \ Group Policy
2. Select **Configure user Group Policy loopback processing mode**
* Looks like:<img width="875" height="643" alt="image" src="https://github.com/user-attachments/assets/b7b45572-0642-4edd-b6d0-c6232f418ad5" />

3. Select Enabled
* Mode: Merge
* Looks like:<img width="758" height="391" alt="image" src="https://github.com/user-attachments/assets/df54d125-2341-490f-ab50-0c9e732ff702" />

### Scope the GPO to only wks01, wks02, mgmt01
#### The GPO needs to apply to machines in two different OUs (Workstations and Management). Cleanest approach: security filtering
1. Create a security group on mgmt01
2. Open Active Directory Users and Computers

* Navigate to a sensible OU (create OU=Groups,DC=groupb,DC=local if you don't have one, or use the Users container)
* Right-click the container \ New \ Group
* Name: CorpWallpaperGroup
* Group scope: Global
* Group type: Security

3. Add the computers to the group
* Or from PowerShell on mgmt01, type:
* Add-ADGroupMember -Identity "CorpWallpaperGroup" -Members "WKS01-GROUPB$","WKS02-GROUPB$","MGMT01-GROUPB$"

#### The $ at the end of the names is required — it's how AD distinguishes computer accounts from users

### Apply security filtering to the GPO
1. Back in Group Policy Management:

2. Click Group Policy Objects → Corporate-Wallpaper
* Scope tab → Security Filtering section
* Click Add… \ type CorpWallpaperGroup \ Check Names
* Remove Authenticated Users
* Now the critical extra step (because of **Microsoft security patch MS16-072**):
* Click the Delegation tab and click Advanced…
* Click Add \ type Authenticated Users
* With Authenticated Users selected, check only Read
* Looks like:<img width="401" height="497" alt="image" src="https://github.com/user-attachments/assets/d4976711-57b1-4f49-a7e6-a1a8adc4775a" />


### Link the GPO
1. Group Policy Management
2. Right-click groupb.local \ Select Link an Existing GPO...
* Select Corporate-Wallpaper
* Looks like:<img width="496" height="455" alt="image" src="https://github.com/user-attachments/assets/df7a2015-05a6-4fa8-8d6a-dcb2af81a9d8" />


# I encountered an issue when testing
# Time to troubleshoot!
# So let's Verify the GPO update
1. The wallpaper wasn't appearing on any of the boxes
2. I did my tests on wks02.
3. I discovered the issue using the following commands:
````
gpresult /r /scope:computer
````

4. This commands returned that my "Corporate-Wallpaper" GPO was included in Applied Group Policy Object.

````
gpresult /r /scope:user
````

5. This command returned that the "Corporate-Wallpaper" GPO was not included in Applied Group Policy Object.

6. It stated:

#### GPOs were not applied because they were filtered out
#### Filtering: Denied (Security)

# 7. This was my solution:
* Back in Group Policy Management:
* Select Corporate-Wallpaper
* In the Delegation tab click Advanced…
* Click Authenticated Users then check **Read** and **Apply Group Policy**
<img width="400" height="491" alt="image" src="https://github.com/user-attachments/assets/4d258f14-b485-4ecc-8d62-a9bb6688b67d" />



### Apply and Test (Again)
1. Now on wks02, wks01, mgmt01 Open Powershell Administrator
2. Type:
````
gpupdate /force
````

3. Loogut and Log back in on all boxes
4. Proof:
* mgmt01:<img width="1403" height="1114" alt="image" src="https://github.com/user-attachments/assets/e3c7e7f0-05f8-464c-871f-627fc60c68cc" />

* wks01:<img width="1393" height="1160" alt="image" src="https://github.com/user-attachments/assets/30bbae28-91c3-4148-b1d4-796626a65000" />

* wks02:<img width="1391" height="1021" alt="image" src="https://github.com/user-attachments/assets/9eb31b40-f0e4-47ce-9db1-8c9dab3626a7" />
