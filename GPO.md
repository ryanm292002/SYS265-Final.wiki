# Firewall Configuration and Setup

- Go to W1 and enter the command prompt
- Allow port 3389 through the firewall to allow RDP

`netsh advfirewall firewall add rule name="Inbound Rule for RDP Port 3389" dir=in action=allow protocol=TCP localport==3389`
- Repeat for W2
# Creating OU's

- Go to Active Directory Users and Computers on MGMT1
- Create a new OU called "Workstations"
- Action -> New -> Organizational Unit
- Move W1 and W2 into the OU
- Click on Computers
- Right click on W1, click on Move, and move it to the new OU you just created
- Do the same for W2



