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

4. 

hostnamectl set-hostname mgmt2-RJD

