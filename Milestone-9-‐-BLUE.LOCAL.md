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

-480utils:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/4eab3874-7448-4b37-a561-6bafdc53f7f3)

### Deliverable 1.  In your video recording, run your set ip function and then ssh into the new ip, do an ipconfig /all.

```
./480driver
ssh benji@10.0.5.7
ipconfig /all
```

## 9.2 ADDS Deployment

- windows.yml:


- windows-playbooks.yml: