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
