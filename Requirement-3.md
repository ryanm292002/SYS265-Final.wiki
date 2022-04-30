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

</pre>

2. For each managed node, I must add a deployer user, and add the sudoers file and the public key of the control node using the following procedure

3. On each Linux host **vi /etc/sudoers.d/rjd**

<pre>
deployer         ALL=(ALL)         NOPASSWD: ALL
</pre>

4. From mgmt2-RJD, run **ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub (hostname goes here)**

5. Then, to verify connectivity, run **ansible all -m ping -i inventory.txt**
![ansiblePONG](https://user-images.githubusercontent.com/71150744/166117741-16a9367e-ca14-4d7f-8cf1-9d23a3c8dc71.PNG)

