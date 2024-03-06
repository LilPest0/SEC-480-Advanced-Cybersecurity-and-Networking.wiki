# 6.1 BlueX Networking

## Deliverable 1
480driver.ps1 should now look like this:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/3219cb23-8c54-475e-997a-74cabdd10da8)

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
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/f1aa2a59-7372-43db-8c91-420aa754b715)

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/4b766109-94bf-42ae-b759-395c2549b2bb)

# 6.2 blueX-fw and more utility functions


## Deliverables 2, 3 & 4

- Add to 480driver.ps1:
```
New-LinkedClone -config_path "./480.son" -sourceVM "vyos-base" -destVM "fw-blue1" -destNetwork "480-WAN"
Set-Network -vmName "fw-blue1" -networkName "BLUE1-LAN" -esxi_host_name $conf.exsi_host_name -vcenter_server $conf.vcenter_server
Start-VMs -name "fw-blue1"
```

- Add to 480utils.ps1:
```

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


































