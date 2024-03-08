# 6.1 BlueX Networking

## Deliverable 1
480driver.ps1 should now look like this:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/ef00f762-7528-4949-a88f-13ea1e72819a)

Extend 480-utils.psm1 to 
- Add a new function (e.g. called New-Network) that creates a Virtual Switch and Portgroup

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/87a0c6f0-9e37-4969-bace-a103099493ec)

Add a new function (e.g. called Get-IP) to get the IP, VM name and MAC address from the first interface of a named VM.

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/76c725b9-03ef-4164-bc1c-aa597ad888bb)

- 480-utils:
```
# Milestone 6
function Get-IP([string] $vCenterServer, [string] $vmName){
    $vm = Get-VM -Name $vmName
    Get-VM -Name $vm | Select-Object Name, @{N="IP Address";E={@($_.Guest.IPAddress[0])}}
    Get-NetworkAdapter -Server $vCenterServer -VM $vm.Name | Format-Table -AutoSize
}

function New-Network ([string] $networkName, [string] $esxi_host_name, [string] $vcenter_server) {
    if(!$networkName) {
        Write-Host -ForegroundColor Red "Enter network name"
        Break
    }
    get-config("480.json")
    connect($vcenter_server)
    if(!$esxi_host_name){
        New-VirtualSwitch -Name $networkName -VMHost $global:config.vm_host
    } elseif($esxi_host_name) {
        New-VirtualSwitch -Name $networkName -VMHost $esxi_host_name
    }
    New-VirtualPortGroup -Name $networkName -VirtualSwitch $networkName
}

function Create-VirtualSwitch([string] $vSwitchName, [string] $portGroupName){
    try{
        Write-Host $vSwitchName
        Write-Host $portGroupName

        New-VirtualSwitch -VMHost '192.168.7.19' -Name $vSwitchName
        Get-VMHost '192.168.7.19' | Get-VirtualSwitch -name $vSwitchName | New-VirtualPortGroup -Name $portGroupName
    }
    catch{
        Write-Host "Error"
        exit
    }
}
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/f1aa2a59-7372-43db-8c91-420aa754b715)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/4b766109-94bf-42ae-b759-395c2549b2bb)

480driver.ps1:
```
Import-Module '480-utils' -Force
480Banner
$conf = Get-480Config -config_path "/home/benji/Documents/GitHub/SEC-480-Advanced-Cybersecurity-and-Networking/480.json"
480Connect -server $conf.vcenter_server
#Write-Host "Select VM"
#Select-VM -folder "BASEVM"

# Deliverable 1
#Get-IP -vmName "480-FW" -vcenter_server "vcenter.benji.local"
#New-Network -networkName 'BLUE1-LAN' -esxi_host_name '192.168.7.19' -vcenter_server 'vcenter.benji.local'
#Create-VirtualSwitch -vSwitchName 'blueVSwitch' -portGroupName '480-WAN-PortGroup'
#Get-VirtualSwitch
```

# 6.2 blueX-fw and more utility functions


## Deliverable 2

- Add to 480driver.ps1:
```
# Deliverable 2
# Do linkedCloner first, then Set-VMNetwork

#linkedCloner -originalVM '480-FW-2'-snapshotOG 'Base' -newVM 'blue1-fw'
#Set-VMNetwork -vmName 'blue1-fw' -networkName '480-WAN-PortGroup' -esxi_host_name $conf.esxi_host_name -vcenter_server $conf.vcenter_server
#Get-VM
```

- Add to 480utils.ps1:
```
function linkedCloner([string] $originalVM, [string] $snapshotOG, [string] $newVM){
    Write-Host $originalVM # = Select-VM -folder "BASEVM"
    Write-Host $snapshotOG
    Write-Host $newVM # = Read-Host "Enter new vm name"
    
    $vm = Get-VM -Name $originalVM
    $snapshot = Get-Snapshot -VM $vm -Name $snapshotOG
    $vmhost = Get-VMHost -Name "192.168.7.19"
    $ds = Get-DataStore -Name "datastore1"
    $linkedClone = $newVM
    $linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
}

function Set-VMNetwork([string] $vmName, [string] $networkName, [string] $esxi_host_name, [string] $vcenter_server){
    $vm = Get-VM -Name $vmName
    Get-NetworkAdapter -vm $vm | Set-NetworkAdapter -NetworkName $networkName
}
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/f64db603-4324-41ea-b4c3-b59ad4478496)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/9be17ef1-162e-411f-b89e-5e770d227678)


## Deliverable 3

- Add to 480driver.ps1:
```
# Deliverable 3
# Status checker, starter and stopper
$vmToCheck = Read-Host -Prompt "VM to obtain status of: "
VMStatus -vmToCheck $vmToCheck

$vmToStart = Read-Host -Prompt "Select VM to start: "
VMStart -vmToStart $vmToStart
Get-VM

$vmToStop = Read-Host -Prompt "Select VM to stop:"
VMStop -vmToStop $vmToStop
Get-VM
```

- Add to 480utils.ps1:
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
        Write-Host "VM is turned off"
    }
}
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/15c099c6-b6f5-4b2a-8206-703a5a6781ef)

## Deliverable 4

- Add to 480driver.ps1:
```
# Deliverable 4
# Network adapter setter
Set-Network -vmName blue1-fw -networkName 'BLUE1-LAN' -esxi_host_name $conf.esxi_host_name -vcenter_server $conf.vcenter_server
Get-VM
```

- Add to 480utils.ps1:
```
function Set-Network([string] $vmName, [string] $networkName, [string] $esxi_host_name, [string] $vcenter_server){
    Get-NetworkAdapter -vm $vmName | Set-NetworkAdapter -NetworkName $networkName
}
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/6be7165e-8ad8-43db-8c02-5ebe46038b56)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/42643c38-cbd7-4882-a734-80c61861a1e5)

# 6.3 Ansible Ping
## Deliverable 5.  Install ansible and show your first ansible ping.

Install dependencies if you haven't already
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

# 6.4 Vyos Configurations
## Deliverable 6.  Replicate the deployment of the vyos base configuration from the 

Your demo should show
- The results of getIP before you run the the vyos ansible playbook
- The successful run of the vyos ansible playbook
- The results of getIP after you run the ansible playbook.


## Deliverable 7.  Provide a video overview of the github documentation, source code and reflections authored in support of this milestone.


































