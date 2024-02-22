## Setup
### Using the keys that Ryan sent us
Log into web client for host:


Select Manage- Licensing
Select Assign License and copy the license key from the e-mail - Check License and then Assign License. Should be all set!

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/ee815135-a7ed-45df-adc6-059bd88bcb4f)

### Assign the license

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/35657b62-9351-41de-ab30-a4c0d8d583af)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/b75cbfba-7492-41bf-8aea-b035a0bd3a51)

***

### Install vscode on xubuntu-wan as well as the powershell extension

```
pwsh
sudo snap install code --classic
sudo apt install git
git config --global user.name "LilPest0"
git config --global user.email "notgivingoutmyemailaddresslol@gmail.com"
git config --list
```

Commit Code
```
sudo wget https://github.com/shiftkey/desktop/releases/download/release-3.1.1-linux1/GitHubDesktop-linux-3.1.1-linux1.deb
sudo dpkg -i GitHubDesktop-linux-3.1.1-linux1.deb
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/52ea8ef9-808f-4972-b98a-4f6b4c08cda1)

Open GitHub Desktop, log in and clone your SEC480 repository

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/5fab8643-3d82-4129-baca-728688c3a74a)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/c0526806-7914-4b30-9874-e27073d5a645)


```
cd /home/benji/Documents
cd GitHub
cd ./SEC-480-Advanced-Cybersecurity-and-Networking
git status
ls
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/ee127b7a-fb7f-45dd-906f-f750e89a43e1)

### Build a module skeleton
```
mkdir modules
cd modules
mkdir 480-utils
cd 480-utils
New-ModuleManifest -Path .\480-utils.psd1 -Author 'LilPest0' -CompanyName 'benji dot local' -RootModule '480-utils.psm1' -Description 'vSphere Automation Module'
ls
touch 480-utils.psm1
cd ../../ 
^C
code .
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/16e5de1c-5b65-4d6f-9cfb-557a92dcec20)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/449eb34e-1bc8-4a1e-964e-ca54b99f6960)

- Install PowerShell extension
- Write in 480-utils.psm1 and run:
```
function 480Banner(){
    Write-host "benji shell"
}
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/48175d80-493f-4386-b29f-01f816d8d50e)

Hit Commit

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/13619859-d2ce-414b-8b68-53a6fc22217a)

'''
git commit -m 'commit'
'''

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/05a4646e-ef51-4d3e-8c8d-7b4243e563bc)

- Hit push in GitHub Desktop

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/ac1a9f6f-ec4e-4bea-b1bd-9093a1b28dd1)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/dec6dee7-04b4-49f5-aac3-de2f02441168)




