# Requirement 3

### Ansible Setup (on Util)

1. Login with a sudo user

2. Run: *sudo apt install ansible sshpass python3-paramiko*

3. *Adduser deployer*

4. *sudo usermod -aG sudo deployer*

5. *passwd deployer* (this needs to be the same password as util)

6. *ssh-copy-id -i /home/deployer/id_rsa.pub deployer@util-RJD*

7. *eval $(ssh-agent)*

8. *ssh-add -t 14400*

9. Now util and mgmt2 can SSH without a password.

10. Create inventory.txt in /etc/ansible formatted as follows:

<pre>
[util]
util-RJD
</pre>

11. Now we can run ansible commands: *ansible all -m ping -i inventory.txt*

### Configure Ansible for use with all Linux hosts

1. Configure inventory.txt to include all hosts (minus Windows workstations and firewall)

<pre>
[cent]
util-RJD
dhcp1-RJD
dhcp2-RJD

[ubuntu]
docker-RJD

[windows]
dfs1-RJD
dfs2-RJD
mgmt01-RJD
dc1-RJD
dc2-RJD

[windows:vars]
ansible_shell_type=powershell
</pre>

2. For each managed node, I must add a deployer user, and add the sudoers file and the public key of the control node using the following procedure

3. On each Linux host **vi /etc/sudoers.d/rjd**

<pre>
deployer         ALL=(ALL)         NOPASSWD: ALL
</pre>

4. From mgmt2-RJD, run **ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub (hostname goes here)**

5. Then, to verify connectivity, run **ansible all -m ping -i inventory.txt** (this command was run before adding Windows workstations)
![ansiblePONG](https://user-images.githubusercontent.com/71150744/166117741-16a9367e-ca14-4d7f-8cf1-9d23a3c8dc71.PNG)

To connect the Windows workstations,

1. Install the OpenSSH server (sshd). Using PowerShell, I ran the following:
<pre>
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
</pre>

2. I also need to set PowerShell as the default shell for SSH connections:
<pre>
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
</pre>

3. Also, create a firewall rule to allow TCP port 22, **New-NetFirewallRule -DisplayName "Allow SSH" -Direction Inbound -LocalPort 22 -Protocol TCP -Action Allow**

4. To SSH in, I follow the format: **USERNAME**@**DOMAIN**@**HOSTNAME**

To ping Windows workstations using Ansible, I must run the following:
<pre>
ansible windows -i inventory.txt -m win_ping -u rjd-adm@rjd.local --ask-pass 
</pre>

![ansiblewinPONG](https://user-images.githubusercontent.com/71150744/166121751-5906f1f1-de1e-49b1-bf2d-ad436fe18025.PNG)

