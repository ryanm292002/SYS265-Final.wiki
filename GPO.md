# Firewall Configuration and Setup

- Go to W1 and enter the command prompt
- Allow port 3389 through the firewall to allow RDP

`netsh advfirewall firewall add rule name="Inbound Rule for RDP Port 3389" dir=in action=allow protocol=TCP localport==3389`
- Repeat for W2
# Creating OU's

- Go to Active Directory Users and Computers on MGMT1
- Create a new OU called "Workstations"
-- Action -> New -> Organizational Unit




