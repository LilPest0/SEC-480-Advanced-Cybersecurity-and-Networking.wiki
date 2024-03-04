# 6.1 BlueX Networking

Extend 480-utils.psm1 to 
- Add a new function (e.g. called New-Network) that creates a Virtual Switch and Portgroup
```
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/c4240b73-405d-4c99-b006-402c87ceae70)
```

Add a new function (e.g. called Get-IP) to get the IP, vm name and MAC address from the first interface of a named VM.
```
![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/95775dc4-dce7-44b0-b6ff-fa88fec6516f)
```



- 480-utils:
```
# Milestone 6
function Create_vSwitch([string] $vSwitchName, [string] $portGroupName){
    try{
        Write-Host $vSwitchName
        Write-Host $portGroupName

        New-VirtualSwitch -VMHost '192.168.7.19' -Name $vSwitchName
        Get-VMHost '192.168.7.19' | Get-VirtualSwitch -name $vSwitchName | New-VirtualPortGroup -Name $portGroupName
    }
    catch{
        Write-Host "Error creating vswitch and port group"
        exit
    }
}
```

# 6.2 blueX-fw and more utility functions

## Deliverable 2.  Use your cloning feature to create a new linked clone of your vyos base image called blue1-fw

- 480driver:
```
# Milestone 6
Write-Host "Create a new virtual switch and port group"
$vSwitchName = Read-Host -Prompt "Enter the name of the virtual switch you wish to create"
$portGroupName = Read-Host -Prompt "Enter the name of the port group you wish to create"
Create_vSwitch -vSwitchName $vSwitchName -portGroupName $portGroupName
Get-VirtualSwitch
#Get-IP -vmName '480-fw' -vcenter_server 'vcenter.benji.local'
#New-Network -networkName 'BLUE1-LAN' -esxi_host_name '192.168.7.19' -vcenter_server 'venter.benji.local'
```

## Deliverable 3.  Create a utility function within 480-utils.ps1 that will start a VM or VMs with by name. 

- 480-utils:

```
function VMStatus([string] $vmToCheck){
    Get-VM -Name $vmToCheck
}
function VMStart([string] $vmToStart){
    try{
        Get-VM -Name $vmToStart
        Start-VM -VM $vmToStart -Confirm
    }
    catch {
        Write-Host "VM is turned on"
    }
}

function VMStop([string] $vmToStop){
    try{
        Get-VM -Name $vmToStop
        Stop-VM -VM $vmToStop -Confirm
    }
    catch {
        Write-Host "VM is off"
    }
}
```

- 480driver:

```
$vmToCheck = Read-Host -Prompt "VM to check status of:"
VMStatus -vmToCheck $vmToCheck
$vmToStart = Read-Host -Prompt "VM to start:"
VMStart -vmToStart $vmToStart
Get-VM
$vmToStop = Read-Host -Prompt "VM to stop:"
VMStop -vmToStop $vmToStop
Get-VM
```

## Deliverable 4.  Create a utility function called Set-Network within 480-utils.ps1 that sets a virtual machine network adapter to the network of your choice.  In your video, demonstrate this against the internal eth1 interface on fw-blue1. 
```
function Set-VMNetwork([string] $vmName, [string] $networkName, [string] $esxi, [string] $vcenter){
    $vm = Get-VM -Name $vmName
    Get-NetworkAdapter -vm $vm | Set-NetworkAdapter -NetworkName $networkName
}
```



# 6.3 Ansible Ping
## Deliverable 5.  Install ansible and show your first ansible ping.




# 6.4 Vyos Configurations
## Deliverable 6.  Replicate the deployment of the vyos base configuration from the 

Your demo should show
- The results of getIP before you run the the vyos ansible playbook
- The successful run of the vyos ansible playbook
- The results of getIP after you run the ansible playbook.


## Deliverable 7.  Provide a video overview of the github documentation, source code and reflections authored in support of this milestone.


































