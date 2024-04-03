## 10.1 Users and Groups
- Build a CSV file of at least 100 users.  There should also be at least two groups..  It turns out that ChatGPT is pretty good at creating test data. 

![image](https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/assets/90120192/2e6b9bad-2a46-47b7-b931-45c8c67a4e1a)

https://github.com/LilPest0/SEC-480-Advanced-Cybersecurity-and-Networking/blob/main/cafemenu.csv

Build an Ansible Playbook that 
- Creates a group for each unique group in the CSV file and places that group in the groups OU created in milestone 9.
- Creates a domain User and assigns that User to the appropriate group with a Random and Secure Password. 

### Deliverable 1.  Demonstrate the completed run of your ansible playbook.  Login to your domain controller as domain admin and issue the appropriate powershell commands that show lookups on two AD-Users that are in different groups.  You should show the user's name, OU and assigned groups.

