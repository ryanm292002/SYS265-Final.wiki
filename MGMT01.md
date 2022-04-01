Loccred: Administrator
pw: sys265!

Network config:
<br> ip: 172.16.1.14/24
<br> gateway: 172.16.1.2
<br> preferred DNS: 172.16.1.2 (fw01, gonna change to dc1 address once its working)
<br> name: mgmt01-RJD


domain admin: RJD-adm
<br> password: sys265!

Join domain created on DC1, make sure to change DNS on mgmt to the address of DC1

Once mgmt is on the RJD domain we can add DC1 to server manager and easily manage our AD and DNS through the GUI

- Make sure RSAT tools are installed on MGMT01 (can be done through add roles and features in Server manager), once that's installed and you have dc1 added in server manager you can use AD and DNS tools

as of 4/1 RJD domain created on domain controller and mgmt01 is configured to remotely use DC1 and both of them are added in DNS