## 10.1 Users and Groups
- Build a CSV file of at least 100 users.  There should also be at least two groups..  It turns out that ChatGPT is pretty good at creating test data. 

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/2e6b9bad-2a46-47b7-b931-45c8c67a4e1a)

https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/blob/main/cafemenu.csv

Build an Ansible Playbook that 
- Creates a group for each unique group in the CSV file and places that group in the groups OU created in milestone 9.
- Creates a domain User and assigns that User to the appropriate group with a Random and Secure Password. 
```
---
- name: Create AD Groups and Users from CSV
  hosts: 10.0.5.81
  vars_prompt:
    - name: admin_user
      prompt: Enter admin username
      private: no
    - name: admin_pass
      prompt: Enter admin password
      private: yes
    - name: domain_name
      prompt: Enter domain name
      private: no

  tasks:
    - name: Read CSV file
      community.general.read_csv:
        path: "/home/benji/Documents/GitHub/SEC-480-Advanced-Cybersecurity-and-Networking/ansible/cafemenu.csv"
      register: csv_data

    - name: Create Groups
      community.windows.microsoft.ad.group:
        name: "{{ item.Type }}"
        ou: "OU=accounts/groups,DC=benji,DC=LOCAL"
        state: present
      loop: "{{ csv_data.list }}"
      loop_control:
        label: "{{ item.Drink }}"

    - name: Generate random password
      ansible.builtin.shell: "openssl rand -base64 12"
      register: random_pass
      changed_when: false

    - name: Create Users
      community.windows.microsoft.ad.user:
        name: "{{ item.Drink }}"
        password: "{{ random_pass.stdout }}"
        ou: "OU=accounts,DC=benji,DC=LOCAL"
        groups: "{{ item.Type }}"
        state: present
      loop: "{{ csv_data.list }}"
      loop_control:
        label: "{{ item.Drink }}"
```

```
ansible-galaxy collection install community.general
ansible-galaxy collection install community.windows
```

- Run playbook. Use inventory file from milestone 9

```
ansible-playbook -i windows.yml milestone10.yml -K
```

### Deliverable 1.  Demonstrate the completed run of your ansible playbook.  Login to your domain controller as domain admin and issue the appropriate powershell commands that show lookups on two AD-Users that are in different groups.  You should show the user's name, OU and assigned groups.



## 10.2 File Services
- Deploy a Server 2019, GUI or Server Core File Server
- Create a playbook that
 - Has a static IP address (pick one)
 - Joins it to the domain
- Create a file share for each group from above and allow read/write permissions to the appropriate groups in Active Directory.
- Create a Group Policy Such that members of each group have mapped drives that point to their groups file share

## 10.3 Windows 10
- Deploy a Windows 10 Workstation
- Create a playbook that
 - Has a DHCP IP address
 - Joins the workstation to the Domain

### Deliverable 2.  Login to the domain as a member of at least two groups and demonstrate you have access to the groups file share but don't have access to another groups file share.  You can demo this through file explorer or powershell.

