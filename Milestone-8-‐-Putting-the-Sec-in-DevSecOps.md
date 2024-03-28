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

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/17f55a32-c0eb-4b39-acce-f91dfdd52f19)

Use Ansible to install a SIEM agent of your choice on a BLUE-LAN based system (not the SIEM).  
- Your goal is to install the server and agent and get the events flowing without manual intervention.

Make a wazuh Ubuntu clone
- Update ubuntu.yaml:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/3d62975a-e5e2-4643-8290-fa59a121ec63)

- 480driver:
'''
New-linkedCloner -originalVM "xubuntu-base" -newVMName "wazuh" 
Set-VMNetwork -vmName "wazuh" -networkName 'BLUE1-LAN' -esxi_host_name $conf.esxi_host_name -vcenter_server $conf.vcenter_server
VMStart -vmToStart "wazuh"
Get-IP -vCenterServer $conf.vcenter_server -vmName "wazuh" 
'''

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/d8d90553-271f-417f-918c-317a100cb714)

Set networking on Wazuh:

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/9c5f8faf-74af-44a7-93fd-4fdb9c596592)

On xubuntu wan, create a new wazuh directory in VSCode and cd into it
```
bash
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/491a70a9-eb3d-46bc-96b0-d9e19a394822)

Write ansible playbook to install Wazuh

wazuh.yml:
```
linux:
  hosts:
  children:    
    ubuntu:
      hosts:
        10.0.5.29:
          hostname: wazuh
        10.0.5.30:
          hostname: ubuntu-1
      vars:
        device: ens33
  vars:
    public_key: "ssh-rsa insertpublickeyhere benji@xubuntu-wan"
    ansible_user: rangeuser
    prefix: 24
    gateway: 10.0.5.2
    name_server: 10.0.5.5
    domain: blue1.local
```

wazuh-playbook.yaml
```
- name: Create wazuh server from remote
  hosts: 10.0.5.29
  tasks: 
  - name: Create wazuh server
    ansible.builtin.copy:
      src: wazuh-install.sh
      dest: /root
    become: true
```

Run playbook
```
ansible-playbook -i wazuh.yml wazuh-playbook.yml -K
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/28b91c28-169d-4796-90c8-307334081068)

Install server via ansible
```
- name: Install server
    ansible.builtin.shell:
      cmd: bash ./wazuh-install.sh -a
      chdir: /root
    become: true
```

Pull and untar the tar file
```
  - name: Pull tar file 
    ansible.builtin.fetch:
      src: /root/wazuh-install-files.tar
      dest: wazuh
    become: true

- name: Untar tar file
  hosts: 127.0.0.1
  tasks:
  - name: Untar tar file
    ansible.builtin.shell:
      cmd: tar xf wazuh-install-files.tar
      chdir: /home/benji/Documents/GitHub/SEC-480-Advanced-Cybersecurity-and-Networking/ansible/wazuh/wazuh/10.0.5.29/root
```

Go back to Wazuh in Chrome and log in this time `https://10/0/5/29`

- Command to find password (run on xubuntu-wan):
```
tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/5f13443c-5c8e-41d3-9ad6-1d9aabadb395)

Update playbook again:
```
- name: Create wazuh agent via remote
  hosts: 10.0.5.30
  tasks:
  - name: Create wazuh agent 
    ansible.builtin.copy:
      src: wazuh-agent-4.3.10.deb
      dest: /root
    become: true
  
  - name: Installing wazuh agent
    ansible.builtin.shell: |
      sudo WAZUH_MANAGER='10.0.5.29' WAZUH_AGENT_GROUP='default' dpkg -i /root/wazuh-agent-4.3.10.deb
      sudo systemctl daemon-reload
      sudo systemctl enable wazuh-agent
      sudo systemctl start wazuh-agent
    become: true
```






