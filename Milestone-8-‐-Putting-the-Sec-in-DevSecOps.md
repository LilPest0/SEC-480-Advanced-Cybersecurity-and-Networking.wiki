Use your 480-Utils Script to deploy the Linux Server of your choice.  May need to do some post-deployment configuration (ubuntu or rocky playbook) to prep the system for ansible. Or can be included in one playbook.

Use Ansible to install the SIEM of your choice on the BLUE1-LAN, examples might include:  Splunk, Graylog, Wazuh, an ELK Stack, Velociraptor, FleetDM.

- I chose Wazuh


- Demonstrate that events are flowing from the agent system to the SIEM
***

480utils:
```
function Edit-VM([string] $vmName, [int] $memAmt, [int] $cpuAmt){
    $vm = Get-VM -Name $vmName
    VMStop -vmToStop $vm
    Get-VM -Name $vm | Select-Object Name, PowerState, MemoryGB, NumCpu, VMHost, Version
    Get-VM -Name $vm | Set-VM -MemoryGB $memAmt -NumCpu $cpuAmt -Confirm:$false
    Write-Host "Upgrade complete" -ForegroundColor Green
}
```

480driver:
```
$vmName = Read-Host "VM to upgrade: "
$memAmt = Read-Host "New memory amount: "
$cpuAmt = Read-Host "New CPU amount: "
Edit-VM -vmName $vmName -memAmt $memAmt -cpuAmt $cpuAmt
```


Use Ansible to install a SIEM agent of your choice on a BLUE-LAN based system (not the SIEM).  
- Your goal is to install the server and agent and get the events flowing without manual intervention.

