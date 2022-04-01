1. Change Network address, hostname and gateway in sconfig
DC1 config:
IP : 172.16.1.12
Gateway: 172.16.1.2
Hostname: dc1-RJD

DC2 config:

_Once you have a connection you can add the server to the server manager in mgmt01_

2. Installing AD services and DNS services on DC1 then adding it to mgmt 1 which makes it easier to initially configure AD and DNS 

To make a redundant ADDS basically it's as simple as instead of making a new forest you just add a second domain controller to an already existing forest. 

**Install ADDS and create new forest**
- Install-windows feature AD-Domain-Services -IncludeManagementTools
- Install-ADDSForest -DomainName RJD.local
- Restart

Allow remote management (so you can manage on mgmt) 
<br>Set-NetFirewallRule -DisplayGroup "Remote Event Log management" -Enabled True

**Install SSH**
<br>Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
<br>Start-Service sshd
<br>Set-Service -Name sshd -StartupType 'Automatic'

**Create a Domain Admin**
<br>New-ADUser -Name RJD-adm -AccountPassword (ConvertTo-SecureString -AsPlainText "sys265!" -Force) -PasswordNeverExpires $true -Enabled $true
<br>Add-ADGroupMember -Identity "Domain Admins" -Members RJD-adm



