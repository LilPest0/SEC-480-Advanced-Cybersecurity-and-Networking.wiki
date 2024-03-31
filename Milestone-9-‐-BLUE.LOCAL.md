## 9.1 Server Core Linked Clone

1. Use 480-utils to create a linked clone of your server 2019 core base, drop it on the BLUE-LAN and call it dc-blue1 Function should exist from prior lab

2. Start dc-blue1 (Use Start-VM Function from prior lab)

- 480driver:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/63e4d8d2-0bc5-4aa2-9fe7-a99f506f6efe)

- 480utils:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/4f427bbe-6883-459c-9d03-6f776e63b499)

3. Create a new function in 480-utils that can set a static ip of for windows systems using the Invoke-VMScript powercli function.  

- 480driver:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/8742d3e0-d11b-4864-ae2c-5286bdeb5a68)

- 480utils:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/4eab3874-7448-4b37-a561-6bafdc53f7f3)

### Deliverable 1.  In your video recording, run your set ip function and then ssh into the new ip, do an ipconfig /all.

```
./480driver
ssh deployer@10.0.5.5
ipconfig /all
```

## 9.2 ADDS Deployment
Create an Ansible Playbook to do the following on dc-blue1 to do the following
- Set the local admin password
- Set the hostname (followed by reboot)
- Create a New Forest/Domain called something like BLUE.local (reboot)
- Create OU structure in AD

windows.yml:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/72872924-fa4b-404e-895d-107e712dfe3c)

windows-playbook.yml:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/38950688-63c0-4f6a-8711-30ebe7b68178)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/c085ddaf-6b9f-40e6-8bd1-46370cea5573)

### Deliverable 2. In your video recording, show the successful execution of your playbook, login as a domain administrator via SSH and issue the following commands.

Run playbook
```
ansible-playbook -i windows.yml windows-playbook.yml --ask-pass
deployer
benji.local
dc-blue1
```

SSH into dc-blue1 again
```
ssh deployer@10.0.5.5
pwsh
hostname
whoami
Get-ADGroupMember -Identity "Domain Admins"
Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=BLUE1,DC=BLUE1,DC=LOCAL' | Format-Table Name
```