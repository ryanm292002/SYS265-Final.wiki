1. On Mgmt01 make a new AD security group called linux-admin, created a new user called Ladmin and added it to the group

2. We did the test on dhcp1, you login with the newly made user in the /etc/sudoers file you add RJD.local\\linux-admin ALL=(ALL) ALL

3. Login with Ladmin run sudo su to test whether you can elevate the Ladmin user to sudo through the newly made security group

![image](https://user-images.githubusercontent.com/71150667/166130088-e07a4f72-1a16-4109-926d-2985c5338ba4.png)

![image](https://user-images.githubusercontent.com/71150667/166130123-5920a05a-7ed8-4602-9ddf-c291553125cd.png)