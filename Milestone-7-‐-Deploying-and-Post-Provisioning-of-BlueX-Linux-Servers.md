## 7.1 Create a Rocky 9.1 Base VM

On xubuntu-wan:
```
wget https://download.rockylinux.org/pub/rocky/9/isos/x86_64/Rocky-9.3-x86_64-minimal.iso
scp Rocky-9.3-x86_64-minimal.iso root@192.168.7.19:/vmfs/volumes/datastore2/isos
```

Create Rocky VM:
- Create/Register VM
 - Thin provisioned
 - Linux Red Hat
 - Network adapter 1: 480WAN
 - CD/DVD Drive: select Rocky ISO

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/ab6e7d94-4394-4513-8260-f9eaa0918785)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/780c99ec-2101-4269-af00-fcc120c1adc6)

- Launch VM and go through wizard

```
sudo -i
sudo dnf install wget
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
ls
cat rhel-sealer.sh
sudo chmod +x rhel-sealer.sh
./rhel-sealer.sh
```

- Power down and take Base snapshot of Rocky

## 7.2 DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw

On 480-FW:
```
conf
show protocols
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
commit
save
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/4ee9d43a-98ff-499e-a786-8b4d84b2f2bf)


On fw-blue
```
conf
show service
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/dd136480-d7a0-4ad4-8cfb-9ca5143309a6)

On xubuntu-wan in vscode, make vyos-blue.yml and fw-blue1-vars.yaml files

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/d7b93139-8a2b-4826-9a00-29d0def85d1c)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/f27dd8a4-fef6-4776-b5dc-57dd43ab3584)

In vscode on xubuntu-wan:
```
ansible-playbook -i inventories/fw-blue1-vars.yaml --ask-pass vyos-blue.yml
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/bef2ca06-c3c3-4b1b-876a-c2ac454d182d)

FW-blue1:
```
conf
show service
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/93e0c958-a926-4a33-8c27-680680c06fe7)

Using your version of 480-utils, create 3 rocky linked clones that land on the BLUE network, picking up a DHCP address.
- Make a blue folder for the blue vms, and put fw-blue in there

Cloning vms:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/1348b0a5-aecc-47a9-ac79-2bfec9b030a8)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/3988ede3-44a0-4e79-a03d-ca82089c397d)

- Add the new vms to the blue folder

Get-IP:

- In 480driver.ps1:
```
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/b8ca2124-fb7d-4fcd-b7f7-427566d22d99)

```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/06fe5a9d-c2c6-4fc7-bbd0-7418849468cb)

## Milestone 7.3 - Create an ansible playbook to do the following on your 3 Rocky servers
- add a public key for the deployer user
- create a sudoers drop-in file for no password elevation to root by deployer
- change the hostname
- change the dhcp ip address to static (10.0.5.10,11,12)

Create rocky-playbook.yml:

Create linux.yaml:

On xubuntu-wan:
```
mkdir –p $HOME/.ssh
chmod 0700 $HOME/.ssh
ssh-keygen
cat id_rsa.pub
```

### Demo:
```
Get-IP
ansible-playbook -i inventories/linux.yaml --ask-pass rocky-playbook.yml -K
Get-IP
```

## 7.4 Post Provisioning Ubuntu 1-2 with Ansible
Using 480-utils, create 2 linked Ubuntu servers on the Blue LAN

Then, similar to what you did for Rocky, create an ansible playbook to

- add a public key for the deployer user
- create a sudoers drop-in file for no password elevation to root by deployer
- change the hostname
- change the dhcp ip address to static (10.0.5.13,14) (netplan templating)

Make ubuntu1 & 2

Create netplan.j2

Create ubuntu-playbook.yml

Create ubuntu.yaml

### Demo:
```
Get-IP
ansible-playbook -i inventories/linux.yaml --ask-pass ubuntu-playbook.yml -K
Get-IP
```

