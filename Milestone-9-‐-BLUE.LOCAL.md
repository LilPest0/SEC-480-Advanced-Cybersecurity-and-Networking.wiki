## Setup
```
ssh root@192.168.7.19
cd vmfs/volumes/datastore1-super19/isos
wget http://192.168.3.120:8000/SW_DVD5_WIN_ENT_LTSC_2019_64BIT_English_-2_MLF_X22-05056.ISO
wget http://192.168.3.120:8000/SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
```

## 9.1 Server Core Linked Clone

1. Use 480-utils to create a linked clone of your server 2019 core base, drop it on the BLUE-LAN and call it dc-blue1 Function should exist from prior lab
2. Start dc-blue1 (Use Start-VM Function from prior lab)
3. Create a new  function in 480-utils that can set a static ip of for windows systems using the Invoke-VMScript powercli function.  

### Deliverable 1.  In your video recording, run your set ip function and then ssh into the new ip, do an ipconfig /all.

## 9.2 ADDS Deployment

- windows.yml:


- windows-playbooks.yml: