# DHCP1 and DHCP2 Setup

**Note: Change vSphere network adapter to group 3 LAN**

1. Log into local champuser account. Add a new local sudo user with **useradd (username)**, **usermod -aG wheel** and **passwd (username)**.

2. **sudo nmtui**

3. Edit a connection

4. ens192

5. IPv4 Configuration - Change to Manual and hit \<Show>

6. Set IP Addressing

**DHCP1**
<br> IP Address: 172.16.1.10/24
<br> Gateway: 172.16.1.2
<br> DNS Servers: 172.16.1.12 & 13
<br> Search domains: RJD.local
<br> Require IPv4 addressing for this connection

**DHCP2**
<br> IP Address: 172.16.1.11/24
<br> Gateway: 172.16.1.2
<br> DNS Servers: 172.16.1.12 & 13
<br> Search domains: RJD.local
<br> Require IPv4 addressing for this connection

7. \<OK>

8. \<Back>

9. Set system hostname

**dhcp1-RJD** and **dhcp2-RJD** respectively

10. sudo yum install -y realmd oddjob oddjob-mkhomedir sssd samba-common-tools

11. sudo realm join RJD.local --user RJD-adm

12. Authenticate with domain admin password

13. **realm list** to verify the command was successful

14. reboot

15. Add DNS entry on mgmt01-RJD

___

Config DHCP services on DHCP 1 and DHCP 2

1. yum install dhcp

2. nano /etc/dhcp/dhcpd.conf
dhcp1: .150-174
dhcp2: .175-200
![image](https://user-images.githubusercontent.com/71150667/163317784-5715bc53-54d4-4bff-8295-c3e2b20f31c2.png)

3. cd /etc/sysconfig/network-scripts/
nano ifcfg-ens192

- change BOOTPROTO to =dhcp

- change ONBOOT to =yes

4. systemctl start dhcpd/ systemctl enable dhcpd
