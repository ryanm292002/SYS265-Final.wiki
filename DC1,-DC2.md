1. 

Change Network address, hostname and gateway in sconfig
DC1 config:
IP : 172.16.1.12
Gateway: 172.16.1.2
Hostname: dc1-RJD

DC2 config: 172.16.1.13 
Gateway: 172.16.1.2
Hostname dc2-RJD

DNS: 172.16.1.12


**DC1**

 _Installing AD services and DNS services on DC1 then adding it to mgmt 1 which makes it easier to initially configure AD and DNS_

_To make a redundant ADDS basically it's as simple as instead of making a new forest you just add a second domain controller to an already existing forest._

2. 

(on dc1) **Install ADDS and create new forest**
- Install-windowsfeature AD-Domain-Services -IncludeManagementTools
- Install-ADDSForest -DomainName RJD.local
- Restart

Allow remote management (so you can manage on mgmt) 
<br>Set-NetFirewallRule -DisplayGroup "Remote Event Log management" -Enabled True

**Install SSH**
PS C:\> Add-WindowsCapability -Online -Name OpenSSH.Client* <br>
PS C:\>Add-WindowsCapability -Online -Name OpenSSH.Server*

**Create a Domain Admin**
<br>New-ADUser -Name RJD-adm -AccountPassword (ConvertTo-SecureString -AsPlainText "sys265!" -Force) -PasswordNeverExpires $true -Enabled $true
<br>Add-ADGroupMember -Identity "Domain Admins" -Members RJD-adm

3. 
On MGMT1 you install RSAT through add server roles and features, then you can add DC1 to server manager and use AD and DNS tools

4. You can then manage DNS to now make DNS entries. On the left you have youre foward lookup zones and your reverse zones. You have to add the reverse zone by entering the subnet of the IP: 172.16.1. then you can contact computers by hostname

 **DC2**
1. Config network through sconfig, change hostname, add to DNS 

2. Once that's configured, joined it to RJD domain through sconfig, then can be added to server manager on mgmt01

3. Promoting it to domain controller and adding it the RJD domain,  when on the additional options section of promoting it to domain controller check off replicate from dc1 

![image](https://user-images.githubusercontent.com/71150667/161312354-1e1f50af-a5b6-42cd-8515-dcd909de8e96.png)


4. Add both ADDS and DNS tools through the add roles and features section of server manager

5. Add 172.16.1 reverse zone to DNS manager for hostname lookup. 



