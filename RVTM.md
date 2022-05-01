| Requirement | Description | Test |
|-------------|-------------|------|
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. | [Link to test video](https://drive.google.com/file/d/1FkBiYZQa9hDP0d9bfD3XePYggGwRBiCa/view) |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [Link to test](https://drive.google.com/file/d/1i_LTF7K65arQgu_1KkhUFhNOl2BqXeRX/view?usp=sharing) |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [Link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-3) |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. | [Link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-4) |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. | [Link to test](https://github.com/ryanm292002/SYS265-Final/blob/main/wiki%20images/5.PNG) |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-6) |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) | [Link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-7) |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-8) |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | [Link to test](https://github.com/ryanm292002/SYS265-Final/wiki/RVTM-requirement-9) |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [Link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-10) |
| 11 | Use Ansible to install an apt-package. | [Link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-11) |
| 12 | Use Ansible to install a yum package. | [Link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-12) |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [Link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-13) |
| 14 | Use Ansible to add a new Windows domain user. | [Link](https://github.com/ryanm292002/SYS265-Final/wiki/Requirement-14) |




