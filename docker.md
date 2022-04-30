# Docker Machine setup

1. In vSphere, change the network adapter to group 3 LAN.

2. Log into champuser.

3. Add a new local sudo user with **useradd (username)**, **usermod -aG sudo** and **passwd (username)**.

4. Run **sudo vi /etc/netplan/00-installer-config.yaml**, and edit it to the following:

![netplan_Ubuntu](https://user-images.githubusercontent.com/71150744/161405964-dd7f389a-f7ad-40f2-9eac-36ab256ee964.PNG)

5. Run **hostnamectl set-hostname docker-RJD**

6. sudo apt -y install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit

7. realm discover RJD.local

8. realm join RJD.local

9. realm list - this verifies that the domain has been joined

10. reboot

11. Add DNS entry on mgmt01

___