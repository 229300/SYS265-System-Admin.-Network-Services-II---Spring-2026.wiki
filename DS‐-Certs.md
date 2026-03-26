## Objectives:
* Create Root + Sub CAs
* Create custom cert templates
* Deploy custom cert templates for auto enrollment via GPO

## Prepare

* Certificate Authorities (CA) are paramount in creating the “web of trust” we use daily. In this exercise as reviewed in class, you will create 2 CAs and deploy a custom certificate template for user auto enrollment via GPO.

* Additionally, as we discussed in class in this and previous exercises, this exercise provides ~ 80% which requires you to provide the remaining portion. The referenced “Reliable Resources” are rather solid sources which provide in-depth technical detail. Industry relies heavily on in-depth technical resources like this, so I’m introducing this method of learning as yet another way of augmenting your technical learning.

* Add AD CS role on ad01 via mgmt01, selecting its role as a CA. Once installation is finished, select to Configure AD CS. 

* Since we’re making an Enterprise CA, best make certain -adm account is in the Enterprise Admins group before proceeding. Select CA role. Select Enterprise CA setup type. Select Root CA, since it is the first CA. Create a new private key; SHA512 at 4096-bit key length is fairly strong. Specify a Common Name which identifies you. Specify 7 years for the validity period (lucky number and all). 

## Prerequisites:
* Ensure you're logged in with your -adm account (needs to be in Enterprise Admins group)
* Verify your -adm account is in Enterprise Admins:
* On AD01, open Active Directory Users and Computers
* Navigate to Users container
* Find Enterprise Admins group → Right-click → Properties → Members tab
* If your admin account isn't listed, click Add and add it
* Looks like:
<img width="839" height="588" alt="image" src="https://github.com/user-attachments/assets/d3b7bad2-61d5-4f82-80bc-89e4303d3a65" />

* Log out and log back in for changes to take effect

### Install the Enterprise Root CA
1. On mgmt01
* Open Server Manager
* Click Manage
* Click Add Roles and Features
2. Server Selection:
* AD01
3. Server Roles:
* Active Directory Certificate Services
4. Next until Role Services:
* Select Certification Authority
* Looks like:
<img width="869" height="619" alt="image" src="https://github.com/user-attachments/assets/45d4eca6-f8e1-4047-9c91-869efd065617" />

* Finish installation
### Immediately after installation, Configure Active Directory Certificate Services (AD CS)
##### Use your admin account that is in Enterprise Admins.

1. Click the warning flag
* Click Configure Active Directory Certificate Services
2. Click Change
* User Name- **daniel.scott-adm**
* After it looks like:
<img width="838" height="625" alt="image" src="https://github.com/user-attachments/assets/aaeedbee-d2a6-41db-a238-4e4a51ca4a5e" />

3. On Role Services page:
* Check Certification Authority → Next
4. Setup Type page: Select Enterprise CA → Next
5. On CA Type page, select Root CA → Next
6. Create a new private key → Next
7. Cryptographic provider: 
* Default Microsoft provider is fine: (RSA#Microsoft Software Key Storage Provider)
* Hash algorithm: SHA512
* Key length: 4096
* Looks like: 
<img width="842" height="621" alt="image" src="https://github.com/user-attachments/assets/bbe4d6c1-e74a-49ab-abf6-6054e6a33b62" />

8. Give the CA a name:
* Looks like: 
<img width="840" height="621" alt="image" src="https://github.com/user-attachments/assets/926736a8-a8a7-4efd-ad16-3bcf28017343" />

9. Validity period:
* 7 years
10. Review Confirmation page
* Looks like: 
<img width="841" height="619" alt="image" src="https://github.com/user-attachments/assets/b94b87fa-3f34-4fd8-a7d8-305e467b1f3b" />

* Click Configure
* Successful Configuration: 
<img width="613" height="146" alt="image" src="https://github.com/user-attachments/assets/402565c4-1a8a-4072-aa26-c9d5018d7780" />


### Add Certificate Authority Management Tools on MGMT01
1. With the new service and its configuration is on ad01, now add the appropriate feature on mgmt01
* Select MGMT01 from server pool → Next
* Click Next on Roles page (don't select any roles)
2. On Features page:
* Expand Remote Server Administration Tools
* Expand Role Administration Tools
* Expand AD CS and AD DS Tools
* Check Certification Authority Tools (check both "CA Management Tools" and "Online Responder Tools" if available)
* Looks like: 
<img width="875" height="621" alt="image" src="https://github.com/user-attachments/assets/5b272bd9-f4ad-4ed1-9d49-ad4cbb4a5eeb" />
3. Install: 
<img width="871" height="618" alt="image" src="https://github.com/user-attachments/assets/d39be72c-931b-46cd-b09d-3aac9cc1ae8f" />

### View Export Root CA Certificate
1. On mgmt01 Navigate to **AD CS**
2. Right click AD01-DANIEL and select Certificate Authority
<img width="1416" height="887" alt="image" src="https://github.com/user-attachments/assets/6feddc9e-0486-4e87-bf10-ee72f8edfa77" />

* Looks like:
<img width="833" height="297" alt="image" src="https://github.com/user-attachments/assets/047f813b-8493-4e72-8577-9d2bee54e931" />

3. Inside certsrv 
* Right-click Daniel's Root CA → Properties
* Under the General tab, you'll see CA certificates: with Certificate #0 listed
* Select Certificate #0 → click View Certificate
* Looks like:
<img width="440" height="595" alt="image" src="https://github.com/user-attachments/assets/f747c2ce-a00a-445f-9ccc-bd96aa4695fa" />

4. Notice:
* Issued to: Daniel's Root CA
* Issued by: Daniel's Root CA ← **(self-signed! Because it's the Root)**
* Looks like:
<img width="488" height="618" alt="image" src="https://github.com/user-attachments/assets/e21104b7-f049-46fa-8b38-a0124e13d281" />

5. Export the Root CA Certificate 
* Click the Details tab → click Copy to File...
* Click Next in the Certificate Export Wizard
* Select DER encoded binary X.509 (.CER) → Next
* Open Admin Powershell

Type: 
* New-Item -Path "C:\CertEnroll" -ItemType Directory
* New-SmbShare -Name "CertEnroll" -Path "C:\CertEnroll" -FullAccess "Everyone"
* Looks like:
<img width="915" height="352" alt="image" src="https://github.com/user-attachments/assets/48e8daa2-76ce-4c29-9488-925480421ac3" />


* Browse to the shared location I just made
* Name it something like RootCA.cer → Next
* Looks like:
<img width="603" height="233" alt="image" src="https://github.com/user-attachments/assets/7f541d2c-4e2f-4664-8019-f6316fb73abf" />

* Click Finish and Displays the Export was Successful

### Install the Subordinate CA on mgmt01
1. On mgmt01 open Server Manager
* Manage → Add Roles and Features
2. Server Roles:
* Check Active Directory Certificate Services
3. Role Services Check both:
* Certification Authority
* Certification Authority Web Enrollment
* When prompted about IIS dependencies, click **Add Features** and leave IIS defaults as-is
* Click Next → Install
* Successful Install:
<img width="523" height="81" alt="image" src="https://github.com/user-attachments/assets/6b571f9c-67d0-4734-bd82-136cc7977fa0" />


### Configure the Subordinate CA
1. Click the ⚠️ flag → Configure Active Directory Certificate Services
2. Credentials:
<img width="841" height="621" alt="image" src="https://github.com/user-attachments/assets/ad5b0f49-df41-48d9-a675-a3b8715e9589" />

3. Role Services:
* Check both:
<img width="840" height="456" alt="image" src="https://github.com/user-attachments/assets/af042c4d-e3f0-4c20-9c39-f9bf2e6e8fba" />

4. Setup Type:
* Select Enterprise CA → Next
5. CA Type
* Select Subordinate CA → Next
6. Create a new private key → Next
7. Cryptography: 
* Default Microsoft provider is fine: (RSA#Microsoft Software Key Storage Provider)
* Hash algorithm: SHA512
* Key length: 4096
8. CA Name:
* Common Name = Daniel's Issuing CA → Next
9. Certificate Request
* Select Send a certificate request to a parent CA
* Under "Parent CA:", select your Root CA (should auto-detect)
* Looks Like:
<img width="846" height="616" alt="image" src="https://github.com/user-attachments/assets/050133e9-0c9e-4bd7-862c-88e567773616" />

* Click Next
10. Confirmation:
* Looks like:
<img width="629" height="508" alt="image" src="https://github.com/user-attachments/assets/4b17e90d-c4ca-4133-95fd-0bc503dbfe56" />

11. Configure
* Looks like:
<img width="609" height="222" alt="image" src="https://github.com/user-attachments/assets/8e355a27-e1a7-4bca-bd07-0c09967f040a" />

### Verify the Sub-CA Certificate
1. Right click MGMT01-DANIEL and select Certificate Authority:
<img width="1416" height="892" alt="image" src="https://github.com/user-attachments/assets/5bd4b099-4429-44f1-9339-b01d52beebde" />

2. Certsrv looks a bit different this time -- Now it's my Sub-CA:
<img width="669" height="211" alt="image" src="https://github.com/user-attachments/assets/dfc84b4e-c899-4061-a05c-cde6267802cb" />

3. Inside Certsrv:
* Right-click the new Sub-CA → Properties
* Select Certificate #0 → View Certificate
4. Notice:
* Issued to: Daniel's Issuing CA
* Issued by: Daniel's Root CA ← (signed by the Root CA, NOT self-signed this time!)
* Looks like:
<img width="447" height="571" alt="image" src="https://github.com/user-attachments/assets/c51ed2c5-80c0-40a2-9ebd-37bce0194f0b" />

5. View from AD01-DANIEL Certificate Authority:
<img width="835" height="295" alt="image" src="https://github.com/user-attachments/assets/4e0a0295-01ca-436d-b4e4-e90cfe60db42" />

### Configuring Certs
##### On the Sub-CA, you are going to create a custom cert from a cert template to set it up for auto enrollment. Opening its CA console, right-click Cert Templates to manage them. Yes … There are plenty of Cert Templates to choose from. 

##### Instead of modifying an existing Cert Temp, you are going to duplicate one. Duplicating the User Template, name the new template “Champ Lab User”, and edit to add the extension for Smart Card Logon. Since we do not have email in our infra, remove email references from “Champ Lab User”’s Subject Name. Before closing the Cert Template Console, modify the template’s Security to allow Authenticated Users Read + Enroll + Autoenroll permissions

1. Right click MGMT01-DANIEL and select Certificate Authority
* Expand my Sub-CA (Daniel's Issuing CA)
* Right-click Certificate Templates → Manage
#### The Certificate Templates Console opens showing all available templates

2. Duplicate the User Template
* Locate the **User** template
* Right-click **User** → Duplicate Template
#### A new properties window opens for the duplicated template

3. Configure the New Template
* In General Tab:
* Template display name: **Champ Lab User** -- (The template name will auto-fill as ChampLabUser)

4. In Extensions Tab:
* Select Application Policies → click Edit...
* Click Add... → select Smart Card Logon → OK:
<img width="420" height="427" alt="image" src="https://github.com/user-attachments/assets/68648b61-52b8-4109-95d6-0b39a19318f8" />

* Looks like:
<img width="443" height="618" alt="image" src="https://github.com/user-attachments/assets/fd931908-0735-48e3-b8aa-bd0ada17d00e" />

5. Navigate to Subject Name Tab:
* Remove email references
* Uncheck ☐ Include e-mail name in subject name
* Uncheck ☐ E-mail name
* Apply
* Looks like:
<img width="443" height="619" alt="image" src="https://github.com/user-attachments/assets/6045ad84-b554-4d8e-8c9c-82add7735596" />

6. Navigate to Security Tab:
* Select Authenticated Users
* Allow: **Read, Enroll, Autoenroll**
* Click Apply → Click OK
* Looks like:
<img width="444" height="620" alt="image" src="https://github.com/user-attachments/assets/0a8fcb77-3c7c-412c-9475-264277daee3d" />

7. Issue the New Template on the Sub-CA (Daniel's Issuing CA - MGMT01)
* Back in MGMT01-DANIEL Certificate Authority, under Daniel's Issuing CA
* Right-click Certificate Templates → New → Certificate Template to Issue
* Select Champ Lab User from the list → OK:
<img width="644" height="414" alt="image" src="https://github.com/user-attachments/assets/33af4af6-22f7-4ed9-8d58-f674709aca8e" />

* Under Certificate Templates:
<img width="835" height="446" alt="image" src="https://github.com/user-attachments/assets/4fce5597-52e7-4678-82e6-ce2e7b88c966" />

### Deploy via GPO for Auto-Enrollment

##### The most effective way for auto enrollment is using our good friend, Group Policy. Create a new Group Policy named “Champ Lab Users” at the Domain level (affecting everyone and everything w/in the Domain). Navigate to user > policies > windows settings > security settings > public key policies to enable client auto enrollment and selecting every setting.

##### And now, the moment of truth … logon wks01 and running Powershell as Admin, trigger AD GPO updates via “gpupdate /force”. 

##### First, display the results of the active group policies on wks to confirm the new GPO is applied.

1. Create the GPO
* On mgmt01 → Server Manager → Tools → Group Policy Management
* Expand the domain -- **daniel.local**
* Right-click the domain → Create a GPO in this domain, and Link it here...:
<img width="831" height="291" alt="image" src="https://github.com/user-attachments/assets/0bf9a3cd-7e13-43b0-860d-d251cc7d143c" />

* Name it: Champ Lab Users
* Looks like:
<img width="426" height="198" alt="image" src="https://github.com/user-attachments/assets/61c90fb7-ff02-4d18-915c-7800dec48ebd" />

2. Click Link Group Policy Objects
* Right click Champ Lab Users → Edit:
<img width="613" height="210" alt="image" src="https://github.com/user-attachments/assets/2eb005ec-9876-4460-90a9-bc1639387f3c" />

3. Configure Auto-Enrollment
* Navigate to:
* User Configuration → Policies → Windows Settings → Security Settings → Public Key Policies
* Open Certificate Services Client - Auto-Enrollment
* Set Configuration Model: to Enabled
* Check: Renew expired certificates, update pending certificates, and remove revoked certificates
* Check: Update certificates that use certificate templates
* Looks like:
<img width="443" height="555" alt="image" src="https://github.com/user-attachments/assets/358ef1f0-7634-4500-8940-97ceea6841f9" />

* Click Apply, then OK
* Close the GPO Editor

### Verify on the Workstation (wks01)
1. Naviagte to wks01 vm 
2. Login in using- Username: **daniel.scott-adm**
3. Open Windows Powershell as Administrator
4. Type:
* gpupdate /force
* gpresult /r
5. Looks like:
<img width="758" height="565" alt="image" src="https://github.com/user-attachments/assets/174306be-34b1-489c-ac40-3f704c766847" />

#### Lastly, let’s find the newly auto-enrolled cert by adding the Certificate Snap-in via Microsoft Management Console (mmc).

### Verify the Auto-Enrolled Certificate
1. On wks01
* Windows search → type **mmc**
* File → Add/Remove Snap-in...
* Select Certificates → Add → My user account → Finish → OK
* Looks like:
<img width="1051" height="603" alt="image" src="https://github.com/user-attachments/assets/87dc14ad-332f-4341-8dd5-d484177a30ec" />

2. Navigate to Certificates - Current User:
* Open Personal → Certificates
* Should look like:
<img width="1202" height="398" alt="image" src="https://github.com/user-attachments/assets/8ab7406d-824e-439a-a49b-cf37bc58328b" />

### Windows Admin Center

##### While we might love our Server Management Console, there’s another alternative tool allowing host management, although this one relies upon web services allowing for greater flexibility.

1. Download & Install Windows Admin Center (WAC)
* On mgmt vm Navigate to Microsoft Edge
* Type: https://www.microsoft.com/en-us/evalcenter/evaluate-windows-admin-center
* Fill out the registration form
* Click Download
* Open it:
<img width="876" height="312" alt="image" src="https://github.com/user-attachments/assets/79ee1a84-d0ae-4fe6-af28-a07b2813792a" />

* Select Express setup
* Choose Generate a self-signed certificate
* Disable automatic updates
* Install:
<img width="717" height="553" alt="image" src="https://github.com/user-attachments/assets/3f70bcfa-7e4d-4f3a-956d-c728c9e727de" />

2. After installation, Windows Admin Center (WAC) will be accessible via browser at https://mgmt01-daniel.daniel.local

3. Configure WAC
* Navigate to https://mgmt01-daniel.daniel.local
* Login with -adm account:
<img width="1416" height="881" alt="image" src="https://github.com/user-attachments/assets/637783ac-d835-4101-bc8f-d17d41d29912" />

* Install:
<img width="717" height="553" alt="image" src="https://github.com/user-attachments/assets/3f70bcfa-7e4d-4f3a-956d-c728c9e727de" />

2. After installation, Windows Admin Center (WAC) will be accessible via browser at https://mgmt01-daniel.daniel.local

3. Configure WAC
* Navigate to https://mgmt01-daniel.daniel.local
* Login with -adm account:
<img width="356" height="314" alt="image" src="https://github.com/user-attachments/assets/e373b988-5430-41df-abcf-d49879376364" />

4. Add connections:
* Click Add → Add Manually → Servers → add ad01:
<img width="581" height="699" alt="image" src="https://github.com/user-attachments/assets/587947e0-5630-4dfe-ba99-9509c0743500" />

* Click Add → Add Manually → Windows PCs → add wks01:
<img width="1416" height="882" alt="image" src="https://github.com/user-attachments/assets/dbe9797a-adf0-4c3c-9002-26ae79cf5af6" />

##### mgmt01 should already be listed as the Gateway

5. Install extensions:
* Go to Settings (gear icon) → Extensions
* Install: Active Directory and DNS extensions
AD Looks like:
<img width="1416" height="880" alt="image" src="https://github.com/user-attachments/assets/8d8221f1-f253-46e5-9409-4127da47cbc6" />

DNS:
<img width="1416" height="884" alt="image" src="https://github.com/user-attachments/assets/861ebc26-9f78-40c3-bb18-c5b1e21f7135" />

* Uninstall: All Azure and All Cluster extensions
* Azure:
<img width="1031" height="593" alt="image" src="https://github.com/user-attachments/assets/480d67ad-fec1-4e2a-8f64-2496a47d6e34" />

Cluster:
<img width="1059" height="600" alt="image" src="https://github.com/user-attachments/assets/00796ff5-7bd1-45ab-927a-c2c4b68a980e" />


### DNS View:
<img width="1259" height="823" alt="image" src="https://github.com/user-attachments/assets/b800dfe8-6567-40df-9c37-baf53aae226d" />

### AD DS View:
<img width="1261" height="839" alt="image" src="https://github.com/user-attachments/assets/0db9086d-665c-4466-8ca0-6aa162fad059" />
