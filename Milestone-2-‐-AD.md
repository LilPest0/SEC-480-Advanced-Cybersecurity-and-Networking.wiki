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

- Settings

- Power on dc1 and open console in new tab

### Windows Server Setup

## Video Demo