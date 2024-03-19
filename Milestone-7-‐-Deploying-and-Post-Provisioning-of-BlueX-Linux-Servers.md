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

`NOTE TO FUTURE BENJI: TAKE SNAPSHOT OF ROCKY`

## 7.2 DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw

On 480-FW:
```
conf
show protocols
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
commit
save
```

On xubuntu-wan in vscode, make vyos-config.yml and fw-blue1-vars.yml files

On fw-blue1
```
conf
show service
```

In vscode on xubuntu-wan:
```
ansible-playbook -i inventories/fw-blue1-vars.yaml --ask-pass vyos-blue.yml
```

FW-blue1:
```
conf
show service
```

Using your version of 480-utils, create 3 rocky linked clones that land on the BLUE network, picking up a DHCP address.
- Make a blue folder for the blue vms, and put fw-blue, rocky-1,2&3 in there

Cloning vms:

Get-IP: