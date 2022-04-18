1. 
Change PW occurs when first logging in 

2.

Use the following commands to add a new sudo user:
adduser username
usermod -aG sudo username

3. 

TO CONFIG NETWORK: Networking
edit the /etc/netplan/CONFIGFILENAME.yaml

![image](https://user-images.githubusercontent.com/71150667/161331591-188a935b-451e-4c4d-a825-efc59ba21aea.png)

run _netplan apply_

4. update

run _apt-get update_

5. Change hostname

run _hostnamectl set-hostname mgmt2-RJD_

6 . Install Realmd to add mgmt2 to domain

- sudo apt -y install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
- realm discover RJD.local
- realm join RJD.local

7. Add DNS entry on MGMT01

___
# Ansible Setup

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