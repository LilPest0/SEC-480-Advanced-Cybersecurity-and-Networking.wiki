## 7.1 Create a Rocky 9.1 Base VM

SSH into the ESXI to download Rocky
```
ssh root@192.168.7.19
cd vmfs/volumes/datastore1/isos
wget http://192.168.3.120:8000/Rocky-9.1-x86_64-minimal.iso
```

Create Rocky VM:
- Create/Register VM
 - Thin provisioned
 - Linux Red Hat
 - Network adapter 1: 480WAN
 - CD/DVD Drive: select Rocky ISO


- Launch VM

```
sudo -i
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
ls
cat rhel-sealer.sh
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