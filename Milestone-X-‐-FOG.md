## Prep
- Download a Rocky 8 minimal ISO from here: https://rockylinux.org/download/

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/a58a1c37-3c73-4fde-93b9-a923d07b25dd)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/0baba229-d050-4fbc-98cc-44e4669c77d9)

Upload the ISO here

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/e728b64b-ab42-4b3c-bd8b-0f8e835e0523)

- Create a new VM, 2 CPU, 2GB RAM, and add a 2nd hard disk drive in the VM options *(this disk is important for this milestone!)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/ce7fa7e6-3a10-40f5-9daf-5b57ba25a188)

- The demo video will mention this 2nd disk creation happening in Milestone 4, again, we are not using a base from M4, we are creating a new one now.

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/fe9b749d-216a-4c01-b8b9-666cc9746908)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/c02aee6a-879a-4edb-b14d-2427c2f8e9a7)

- Install OpenSSH Server, disable IPv6

```
sudo dnf upgrade --refresh
rpm -qa | grep openssh-server
sudo dnf install openssh-server
sudo systemctl enable sshd
sudo systemctl start sshd
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/d018d360-e34e-474c-9308-e0d9411911de)

Disable ipv6 with `nmtui`

- Use prep script from Milestone 4 *(prep script is an Ubuntu sealer, with Rocky there may be some things that are different, like the package manager for example, I’ll leave this to you to adjust!) **SKIP THIS IF YOU'RE UP TO DATE IN THE MILESTONES**
- Power down, detach ISO, snapshot for FOG Base

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/0bce1da4-35ec-486d-897d-253f1b902dcd)

- Using your PowerCLI scripts and TechJournal you built for Milestones 4.2 & 4.3, create a new linked clone from your Rocky Base and name it “FOG”

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/bdc36b42-3116-44f0-9c3a-01f26e3ba791)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/d5dbf9c6-c133-400a-a0b5-1a1dd6af2ec6)

## Fog Installation Tasks
_*Note: As explained above, their may be some discrepancies in the video_
[Video 5.1](https://drive.google.com/file/d/1SvKK7z8B4tnCm7jNgKElpEuBAKsFXp61/view?usp=sharing)
- create a fog sudo user
- name the host (fog)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/9423ead1-3e0b-44c4-aac5-3852614b2fa6)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/39aa1abc-349f-46be-b8c9-1e7fdb06bf25)

- static IP of 10.0.17.5 (can use another if this is taken in your environment)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/2ebf1ddf-e1ff-4e9e-8899-75b7e7b18fa3)

- Add A and PTR records for your fog server

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/436c3520-e522-416e-a501-998615ddb8c4)

- Configure the second disk (see demo)
- Adjust SELinux - permissive or off, and allow FOG needed services through firewall
- Install FOG (this may take some time, fog installer is slow, be patient!)

If you can't see the webpage, ssh into FOG from xubuntu-wan and do this:
```
sudo firewall-cmd --add-service=dhcpv6-client --permanent
sudo firewall-cmd --add-service=ftp --permanent
sudo firewall-cmd --add-service=https --permanent
sudo firewall-cmd --add-service=mountd --permanent
sudo firewall-cmd --add-service=mysql --permanent
sudo firewall-cmd --add-service=nfs --permanent
sudo firewall-cmd --add-service=proxy-dhcp --permanent
sudo firewall-cmd --add-service=rpc-bind --permanent
sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --add-service=tftp --permanent
```

## Image Capture Tasks

Note: Capture target must be a normally installed system before capturing. FOG can't capture an ISO.

[Video 5.2](https://drive.google.com/file/d/1iL0guYnOPxmIChsfxkMSZIFyU02XcxWC/view?usp=sharing)

 - *From ~3m - Xm of the video, Devin will overview some PowerCLI basics, we’ve already done this so you can skip around as needed after the first 3 minutes
 - *~18:25m in the video, Devin powers off too early when capturing, don’t make this mistake if you’re following step-by-step!
 - *At the end, Devin notes that we will do this with another OS (other than xubuntu), that’s not the case, do this lab with xubuntu as the capture target and deployed OS.
- Configure options 66 & 67 for DHCP on your DC1 (not your Blue DC, remember this was originally done before any of the Blue network was created)

Note: I did this lab using UEFI instead of BIOS. I did this in collaboration with Ryan Gillen as he had never done it this way either.

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/042b5f3d-2a32-4c3f-a0d6-2a2ba1272889)

- From your xubuntu base image, Create a linked image of xubuntu-base called xubuntu-capture-target

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/db7cf5cb-4cba-4363-9541-9785aa9cabb9)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/24691871-c4ed-49cc-998c-660ce5fb697c)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/7df40dcc-2cce-40c3-977c-072d95c98e11)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/723cee1b-1fb6-4011-bb7c-e0f6bd26a695)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/5de1cf93-667b-4e38-8ecc-959b8b0dce7d)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/d4d86ed8-0c59-489b-bd87-9835f17ec7f8)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/c61ad4ae-f944-45fe-a360-8ca8f573e76e)

- Deploy your image to xubuntu-deploy

## Deliverables

Deliverable 1. Navigate to fog.yourname.local and show the fog dashboard with green circles indicating that fog and its storage services are up and running (see video 5.1).

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/fd9954c9-f715-43ed-b36c-3a0233618c96)

Deliverable 2. Show evidence of your xubuntu capture within fog's image management screen similar to this:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/e5d35eda-017a-40be-b685-2b7e65f74a30)

Deliverable 3.  Show evidence of your xubuntu deploy by either capturing a video or screenshot of the Partclone deployment process similar to the one in Video 5.2

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/e2909f45-a787-4aac-938e-c73e445ad847)

Deliverable 4.  Pick any OS, Xubuntu is fine, and go through the base vm creation, fog capture and deploy process.  For Windows 10, you will need to sysprep an image just as you did for server 2019. 

- create new vm manually in esxi
- dont need to attach iso to it
- need to set it up with uefi instead of bios

Deliverable 5.  At the end of your video demonstration, capture a structured walk through of all the wiki content you generated in support of this milestone (this is instead of a link)

