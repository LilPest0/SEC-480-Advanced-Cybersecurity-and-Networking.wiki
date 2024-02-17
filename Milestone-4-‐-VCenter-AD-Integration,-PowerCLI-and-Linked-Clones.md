## Milestone 4.1 Active Directory LDAPs SSO Provider
### LDAPS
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

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/748b8768-489b-47e8-ab9a-ead03288e455)


![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/db61197a-5b2d-4422-a56a-9ef4119317cb)

- Go to AD CS in Server Manager, dc1 > Certification Authority
- Observe Certificate

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/bbc2d7d1-8861-4ecc-843f-35f5182c8194)

### Join Active Directory Domain to vCenter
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

### Copy AD cert to xubuntu-wan
- Find the Cert Filepath and move it to Downloads
```
scp C:\Users\deployer\Downloads\benji-DC1-CA.p12 benji@10.0.17.100:/home/benji/Documents
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/7440f02e-7c35-41da-b5e6-f1eecf3e32c9)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/543b3875-05cd-44dc-b111-77e4eacd2519)

- Import and activate cert
```
sudo openssl pkcs12 -in /home/benji/Documents/benji-DC1-CA.p12 -clcerts -nokeys -out benjicert.pem
ls
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/3d827a5c-510b-4b86-a4c8-8cef84e4f076)

- Import and activate cert
```
sudo -i
cd /etc/ssl/private
ls
sudo openssl pkcs12 -in /home/benji/Documents/benji-DC1-CA.p12 -nocerts -out benjikey.pem
sudo openssl rsa -in benjikey.pem -out benjikey-nopass.pem
chmod 600 /etc/ssl/private/benjikey.pem
chmod 600 /etc/ssl/certs/benjicert.pem
cd ..
openssl s_client -connect DC1.benji.local:636 -showcerts
```

Copy your certificate to a text file called `benji.cert`

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/1af35d56-5572-49e1-8747-e28ed072aec2)

- Go to vCenter on xubuntu-wan
- Go to administration, then single sign on configuration
- Add identity source

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/0015d7d8-3d3a-420d-a0e5-07d124738596)

### Deliverable 1 - Show the Active Directory based SSO login banner in the upper right corner of vcenter

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/49c64300-3d90-427f-a044-96ab8c3d0183)

## Milestone 4.2 Powershell, PowerCLI and Our First Clone

- Ansible

xubuntu-wan:
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
cat >> ~/.ansible.cfg << EOF                                                               
host_key_checking = false
EOF
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/b3438d08-1447-49ed-ad21-920a7c984d3d)


- PowerCLI

```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/cb5d451a-4fda-4993-a3db-d8bbf15207f0)

- Connect to vcenter
```
$vcenter="vcenter.benji.local"
Connect-VIServer -server $vcenter
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/28d1cb22-0965-429c-8bac-cafd00cf0b3d)

- See VMs and Set Snapshots as VMs
```
Get-VM
$vm = Get-VM -Name dc1
$vm
$snapshot = Get-Snapshot -VM $vm -Name "Base-dc1"
Get-VMHost
$vmhost = Get-VMHost -Name "192.168.7.19"
$vmhost
Get-DataStore
$ds = Get-DataStore -Name "datastore1"
$ds
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/83793d7a-4f27-418a-94d4-197a2d17cf1e)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/b9967c9d-1c4f-4024-a995-35ad14f08234)

- Make Linked CLone

```
$linkedClone = "{0}.linked" -f $vm.name
$linkedClone
$linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newvm = New-VM -Name "server.2019.gui.base" -VM $linkedVM -VMHost $vmhost -Datastore $ds
$newvm
$newvm | New-Snapshot -Name "Base"
Get-VM
$linkedvm | Remove-VM
Get-VM
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/0cb6d4af-dd53-49b4-811d-27cb0b83b8c3)

- Cloner.ps1

```
sudo nano cloner.ps1
```

- Paste in [Cloner.ps1](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/blob/main/cloner.ps1) script

```
ls -l
sudo chown benji:benji cloner.ps1
./cloner.ps1
Get-VM
```

## Milestone 4.3 Ubuntu Server Base VM and Linked Clone
### Create an Ubuntu 22.04.1 VM

- On xubuntu-wan, go to vSphere
- Hamburger menu > Inventory > 480-Benji > New Folder > New VM & Template Editor
- Move VMs to respective folders

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/cfef1b20-2a67-4be6-90f5-fa35e721cb27)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/fa5368d7-94b2-4860-a9d1-dd8836b4c379)

- Make new VM with xubuntu

https://mu.releases.ubuntu.com/22.04.1/
https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/e164158b-3679-4ad7-871c-a8c80cc9c8c7)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/ae7ea1ab-e8e6-461a-a1cc-9d5346ea2d3e)

- Power on and open console
- Go through wizard with defaults
- Create a rangeuser profile

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/e7d9a6bc-1a0a-4fd1-a4f5-90b6ae06a8e8)

- No snaps
- Finish install and reboot

When install is complete:
```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1

sudo -i
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh
ls
cat ubuntu-server.sh
ls -l
chmod +x ubuntu-server.sh
./ubuntu-server.sh
ls
```

Ooooh purple

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/bf73d9a3-66cf-4f33-9d23-e44d4c6c552e)

- Enter
- Remove everything but snap

```
rm ubuntu-server.sh
ls
shutdown
poweroff
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/cd87168b-c9a6-46c8-8c41-7a9c46b07fc6)

- Go back to vsphere, change xubuntu-base from Datastore ISO to Host Device\

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/6ad6bce6-00a6-4a88-ac63-80d13a584a14)

- Take snapshot

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/8b31be24-1c25-4964-8510-6c86edf45caf)

- Move vm to the BASEVM folder

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/449a851f-4f22-4b2a-a7c1-5a2952378d8e)

## Use powercli to make an Ubuntu linked clone
On xubuntu-wan:
```
pwsh
$vcenter="vcenter.benji.local"
Connect-VIServer -server $vcenter
nano cloner2.ps1
ls -l
./cloner2.ps1
Get-VM
```
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/de5e3308-395a-457b-9931-1450465dae8d)

In vSphere, move new VM to PROD

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/c8a451cb-8979-4873-a176-933cb7b48cc2)

## Deliverables
### Deliverable 1.  Show the Active Directory based SSO login banner in the upper right corner of vcenter

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/382d5112-b059-4f4b-9e4f-faa5355989df)

### Deliverable 2.  Show the extracted base VMs from vyos, dc1 and xubuntu.  Show the code you used to perform that extraction with a sample run.

xubuntu-WAN:
```
pwsh
$vcenter="vcenter.benji.local"
Connect-VIServer -server $vcenter
nano cloner.ps1
./cloner.ps1
Get-VM
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/e77b4c5f-864f-4c06-aad7-7c5b37458551)

Added this line to the end of cloner.ps1:
`cloner -originalVM "480-FW" -snapshotOG "Base-VYOS-FW" -newVM "demo"`

### Deliverable 3. Show the awx linked clone.  It should pick up a DHCP ip address on 480-WAN

`ip a`

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/47e794cf-c4b3-4df0-af24-eed52fe6c919)














