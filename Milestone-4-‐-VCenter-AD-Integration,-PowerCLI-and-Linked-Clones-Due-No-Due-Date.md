# Milestone 4.1 Active Directory LDAPs SSO Provider
## LDAPS
- In Powershell as admin on dc1:
```
Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
$c = Get-Credential
Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CACommonName dc1Cert2 -Credential $c -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 3
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/6608be7b-a89d-4362-aedd-dae28645ef38)

- Restart dc1
- In Powershell as admin on dc1:
```
netstat -ano | findstr 636
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/db61197a-5b2d-4422-a56a-9ef4119317cb)

- Go to AD CS in Server Manager, dc1 > Certification Authority
- Observe Certificate

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/bbc2d7d1-8861-4ecc-843f-35f5182c8194)

## Join Active Directory Domain to vCenter
- Go to vSphere in xubuntu-wan > Menu > Administration
- Single Sign On > Configuration > Identity Provider > Active Directory Domain

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/b3e190b1-4c6f-49dc-85bf-3ae749a79ba2)

- Join AD

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/a7abce86-a483-44ba-87d7-c6be7a06ac71)

- Reboot Node


On dc1:
- AD DS > dc1 > Active Directory Users and Computers > benji.local > new > Organizational Unit

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/45d40fb6-ffed-47e2-80e4-981a308bc687)

- Make another OU within 480 called "Accounts"

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/71b29446-6285-4ab5-82a1-65b2d9de097c)

- Make another OU within Accounts called "ServiceAccounts"
- Make a new user in ServiceAccounts

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/c76ac430-cf41-45f8-ad4d-23ae741915d5)

## Copy AD cert to xubuntu-wan



