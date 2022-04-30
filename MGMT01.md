
1.
Network config:
<br> ip: 172.16.1.14/24
<br> gateway: 172.16.1.2
<br> preferred DNS: 172.16.1.2 (fw01, gonna change to dc1 address once its working)
<br> name: mgmt01-RJD


2. 
Join domain created on DC1, make sure to change DNS on mgmt1 to the address of DC1

- _Once mgmt is on the RJD domain we can add DC1 and eventually other servers to server manager and easily manage our AD and DNS through the GUI_

- _Make sure RSAT tools are installed on MGMT01 (can be done through add roles and features in Server manager), once that's installed and you have dc1 added in server manager you can use AD and DNS tools_

3. Change DNS to 172.16.1.12 and .13 once DC1 an DC2 are setup 


