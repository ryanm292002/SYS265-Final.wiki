# DFS 1 & 2 Setup Documentation

1. Change Network Adapter settings in vSphere to group3 LAN

2. Change local administrator password

3. **sconfig** to configure Ip information

4. Option 8 for network settings

5. Option 1 for the network adapter

6. Option 1 to set the IP addressing information

**DFS1**
<br> Static IP Address: 172.16.1.21
<br> Subnet Mask: 255.255.255.0
<br> Default Gateway: 172.16.1.2

<br> **DFS2**
<br> Static IP Address: 172.16.1.22
<br> Subnet Mask: 255.255.255.0
<br> Default Gateway: 172.16.1.2

7. Option 2
<br> Preferred DNS Server: 172.16.1.12
<br> Secondary DNS Server: 172.16.1.13

8. Option 4 - Return to menu

9. Option 1

10. D (for Domain)

11. Specify domain and domain admin username

12. Provide admin password

13. Yes when asked to change computer name before restart

14. Change name to **dfs1-RJD** and **dfs2-RJD** respectively

15. Provide domain admin username

16. Authenticate with the password

17. Yes to restart now

18. Add DNS entry on mgmt01-RJD

#Allow ICMP

From powershell:
<br> netsh advfirewall firewall add rule name="ICMP Allow incoming V4 echo request" protocol="icmpv4:8,any" dir=in action=allow

# SETUP DFS FILE SHARES
0. Create shared folders on dfs1 and dfs2 through computer management, folders will be named their dfs1 and dfs2 respectively. Make sure domain admins have full access, users have read only

1. Add both dfs1 and dfs2 to server manager on mgmt1

2. 
- Through server manager add file server and DFS replication to Dfs 1 & 2

- Add the DFS manager, DFS replication and DFS namespace on mgmt1

3. Make mgmt01 the namespace server

call it dfsshare // change to everyone can read and write to the share

4. Make a new folder within the new namespace

- called RJD, added both the shared folders from step #0, make a replication group when the popup shows

5. When in replication wizard make dfs1 the primary memeber and use a full mesh topology