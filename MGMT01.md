Loccred: Administrator
pw: sys265!

Network config:
ip: 172.16.1.14/24
gateway: 172.16.1.2
preferred DNS: 172.16.1.2 (fw01, gonna change to dc1 address once its working)
name: mgmt01-RJD


domain admin: RJD-adm
admin: RJD

Join domain created on DC1, make sure to change DNS on mgmt to the address of DC1

Once mgmt is on the RJD domain we can add DC1 to server manager and easily manage our AD and DNS through the GUI

- Make sure RSAT tools are installed on MGMT01 (can be done through add roles and features in Server manager)