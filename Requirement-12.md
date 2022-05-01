# Requirement 12

![yum](https://user-images.githubusercontent.com/71150744/166127458-3bf2a25b-7b6f-4149-be20-cc53dfae2fb9.PNG)

This shows the vim package being installed using ansible. Ansible has a built in module for the yum package manager. This way, we can contact any device (util in this example) and install packages, remove packages, or check that packages are installed. The command is extremely similar between yum and apt, simply selecting the correct host and package manager will result in a success.