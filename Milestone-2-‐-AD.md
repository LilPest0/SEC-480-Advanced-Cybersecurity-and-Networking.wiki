## Windows Sysprep
- SSH into ESXi Server, and go to ISOs
```
ssh root@192.168.7.19
cd vmfs/volumes/datastore1-super9/isos
```
- Open new tab in chrome and navigate to 192.168.3.120:8000
```
wget http://192.168.3.120:8000/SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
```

## Domain Controller
- In vCenter, create new virtual machine.
- Set name and OS
- Select storage
- Settings (Thin Provisioning, VM Network as Network Adapter.

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/543ec8a3-6251-45f8-9a62-bda828b158f8)

- Power on dc1 and open console in new tab

### Windows Server Setup
- Select Windows Server 2019 Standard (Desktop Experience)
- Select Custom Install
- Drive 0
- Set Password
- Open powershell in admin

```
sconfig
5
M
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/6cad7351-00ec-4048-b633-7b8f4c6651b5)

- Search for all updates

- Repeat opening powershell in admin, sconfig, 6 and A until all updates are complete.
- Restart

### Install VMware tools on dc
- On ESXi page, right click dc1, go to guest OS and install VMware tools

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/2206c26c-0b10-4554-9d6c-40bcace30b6e)

- In dc1 console, click file explorer, (D:) drive, VMware tools, setup64
- Go through wizard with defaults, then reboot

## Installing domain controller

- Set network adapter to 480-WAN with assigned IP and hostname of dc1

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/1f648978-bdc5-43a7-9377-4f505540b1c6)

- Log into deployer user
- Run powershell as admin
```
Rename-Computer -NewName "dc1" -DomainCredential Domain01\deployer -Restart
hostname
Get-NetIPConfiguration
```

```
New-NetIPAddress -InterfaceIndex 13 -IPAddress 10.0.17.4 -PrefixLength 24 -DefaultGateway 10.0.17.2
Set-DnsClientServerAddress -InterfaceIndex 13 -ServerAddresses 10.0.17.2
Get-NetIPConfiguration
```

### Install ADDS
```
Add-WindowsFeature AD-Domain-Services
Install-ADDSForest -DomainName benji.local -InstallDNS
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/2ca6669e-2d36-4e10-b758-6b0e154575cc)

- Powershell Admin

```
New-ADUser -Name benji-adm -AccountPassword(Read-Host -AsSecureString "Password") | Enable-ADAccount
Add-ADGroupMember -Identity "Domain Admins" -Members benji-adm
```

***

### Install DNS
```
Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “10.0.17.4.in-addr.arpa.dns”

Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "benji.local" -AllowUpdateAny -IPv4Address "10.0.17.3" 
Add-DnsServerResourceRecordPtr -Name "vcenter" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "benji.local"

Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "benji.local" -AllowUpdateAny -IPv4Address "10.0.17.2" 
Add-DnsServerResourceRecordPtr -Name "480-fw" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "benji.local"

Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "benji.local" -AllowUpdateAny -IPv4Address "10.0.17.100" 
Add-DnsServerResourceRecordPtr -Name "xubuntu-wan" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "benji.local"

Add-DnsServerResourceRecordPtr -Name "dc1" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "benji.local"

Get-DnsServerResourceRecord -ZoneName benji.local -RRType A | Format-Table
Get-DnsServerResourceRecord -ZoneName 17.0.10.in-addr.arpa -RRType PTR | Format-Table
```

```
Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru
Test-DnsServer -IPAddress 10.0.17.4 -ZoneName "benji.local"
```

```
Add-DnsServerForwarder -IPAddress 8.8.8.8 -Passthru
Test-DnsServer -IPAddress 10.0.17.4 -ZoneName "benji.local"
```

## Enable remote desktop
```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

##  Install DHCP
```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
Add-DHCPServerv4Scope -Name “Scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain benji.local -DnsServer 10.0.17.4 -Router 10.0.17.2
Add-DhcpServerInDC -DnsName benji.local -IPAddress 10.0.17.4
Get-DhcpServerv4Scope
Get-DhcpServerInDC
Restart-Service dhcpserver
```

## Video Demo
- From xubuntu-wan:
```
ssh deployer@dc1
hostname
ipconfig
ping champlain.edu
```
```
ip a
nslookup benji.local
ping -c 1 480-fw
nslookup 10.0.17.3
nslookup dc1

ssh benji-adm@benji@dc1
whoami
Get-DnsServerResourceRecord -ZoneName benji.local -RRType A | Format-Table
Get-DnsServerResourceRecord -ZoneName 17.0.10.in-addr.arpa -RRType PTR | Format-Table
Get-DhcpServerv4Scope
```