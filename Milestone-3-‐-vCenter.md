# Milestone 3 - vCenter

### Installing vCenter on xubuntu-WAN
- On the ESXi Server Page, right click to edit settings on Xubuntu-WAN, CD/DVD Drive, select Datastore ISO file to Host Device, put it on vCenter ISO

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/83dd8a55-4e0a-4e3c-88e6-669e7c42ebf7)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/7ad807f6-4207-4b05-8bda-295aef2d3288)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/9be9c6d1-4399-4487-85e5-853a37e4e7db)

- Open xubuntu-WAN
- Terminal:
```
cd /media/benji/VMWare VCSA/vcsa-ui-installer/lin64
./installer
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/462a220c-2fa2-4543-90ae-c225c25c0924)

- Install
- Go with defaults, enter ESXi info

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/5a4525f6-2c2a-45d6-b9c0-bff13e63d011)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/06e939a9-4aa4-4918-98fb-4f00ba0af4c1)

- Tiny Deployment
- Thin Disk Mode
- Install on Datastore1
- Configure Network settings

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/0fef564d-ebe0-43cb-b253-80326603e381)

- Finish install

Stage 2 VMWare Install Wizard

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/e96b5ae1-5c0a-4e0b-8672-e9315f1533be)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/2cbab24d-db55-4958-a835-7502b72df293)

- Click on vCenter link and log in

progress in demo video: 7:36

### Setting Up vSphere

- Right click 10.0.17.3 and make New Datacenter
- 480-DevOps-DataCenter
- Right click on datacenter and add host
- Go through wizard

### Screenshot


