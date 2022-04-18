# Util setup

1. Log into local champuser account. Add a new local sudo user with **useradd (username)**, **usermod -aG wheel** and **passwd (username)**.

2. **sudo nmtui**

3. Edit a connection

4. ens192

5. IPv4 Configuration - Change to Manual and hit \<Show>

6. Set IP Addressing
<br> IP Address: 172.16.1.15/24
<br> Gateway: 172.16.1.2
<br> DNS Servers: 172.16.1.12 & 13
<br> Search domains: RJD.local
<br> Require IPv4 addressing for this connection

7. \<OK>

8. \<Back>

9. Set system hostname
<br> util-RJD

10. sudo yum install -y realmd oddjob oddjob-mkhomedir sssd samba-common-tools

11. sudo realm join RJD.local --user RJD-adm

12. Authenticate with domain admin password

13. **realm list** to verify the command was successful

14. reboot

15. Add DNS entry on mgmt01-RJD

___

Ansible on util 
1. make deployer user: adduser deployer

2. make /etc/sudoers.d/rjd file

add: ![image](https://user-images.githubusercontent.com/71150667/163501094-f42a3fba-124f-4ff3-85e4-e5fdae149c6f.png)

3. Open firewall port 22 = *sudo firewall-cmd --add-port=22/tcp --permanent*

4. Reload firewall

5. Make sure copied id_rsa.pub ends up in /home/deployer/.ssh/authorized_keys directory
