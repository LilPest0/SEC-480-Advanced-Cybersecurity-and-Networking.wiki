# SYS480 - Milestone 1 - Hypervisor Setup

## Setup
### Access the server console iKVM
Access server via `192.168.7.52` through a web browser

### Boot to an ESXi8 Installer USB Stick
Deploy the hypervisor on the server using a USB stick and Rufus.

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/5aed3d59-bbc1-4d98-8adb-3ff369243bf7)
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/bc6ce1cf-6598-4a26-8fc6-4aba76af35ea)

Rufus is a software used for formatting ISOs onto bootable USB drives. We used ESXi for this project, which is an enterprise-class type-1 hypervisor suitable for servers. 

- Once the ISO is done formatting, eject the USB stick and plug it into the server.
- Access the server via web browser
- Reboot the server and spam `F11`

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/0cc6f5d7-8cb3-4973-bf8b-83e1198315a7)
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/4e098c64-51cd-4ab0-bcb1-c2b9df1412cd)

### Install ESXi
- Wait for it to load
- When the installation is complete, you may remove the USB stick and reboot the server
- Make account, go through wizard with defaults

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/ff74dba2-fad8-41b2-8dc8-9f9ca9fc1ae8)
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/ab9e3291-27d6-4c01-b148-3eed77aa2c0f)

### Configure the Management Network
- Activate IPMI and Production Interface
- Select Network Adapters

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/cc10ddd6-316c-4ef5-b2c5-0cae187f5a79)

- Configure IPv4, DNS, and subnet mask to assigned addresses 
- Exit out of everything back to the system setting page

### Access the ESXi web interface
- Navigate to your static IP in Chrome

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/10ce36f5-dc42-4531-88b7-a3498ac64bd6)

### Remove the IPMI interface connection
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/0475eb59-ab54-46cc-910c-7baf9d5b6525)


### Configure any secondary datastores available
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/10dabcdd-70ba-4677-be16-9857e604ecad)

- Make a new partition from "datastore1" called "datastore2." I gave it 1028gb of storage.

### Create a virtual 480-WAN
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/6d1038b6-97e0-4eb6-a6f8-a7a261f8096c)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/9fc16d19-c218-407d-99f7-638522a8aeba)

### Deploy your cyber.local gateway system called 480-fw

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/9ed29688-bf52-4310-9d6f-3068fd772f52)

```
conf
set protocols static route 0.0.0.0/0 next-hop 192.168.7.250
set interfaces ethernet eth0 description CYBERLAB
set interfaces ethernet eth1 description 480-WAN
set interfaces ethernet eth1 address 10.0.17.2/24
set system name-server 192.168.4.4
set system name-server 192.168.4.5
set service dns forwarding listen-address 10.0.17.2
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding system
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 outbound-interface eth0
set nat source rule 10 translation address masquerade
commit
save
ping google.com
show interfaces
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/c4d4a424-5ba8-48ef-9c53-8c6e09a22f29)

### Deploy a 480-WAN based virtual machine (xubuntu-wan)
- From datastore2, load the xubuntu ISO

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/2cfcbac2-c9a8-433e-b6db-4839693d06a8)

- Edit settings and sign in

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/e7efcea9-00c9-4835-a90e-c230d6f9a4db)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/f43f4eb5-1dd3-4e27-979d-f546af100a9d)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/543b4b14-5d12-4ff2-8dac-38f9462fd2ee)







