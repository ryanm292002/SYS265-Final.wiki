1. Create OU with w1 and w2 inside of it

2. Make new gpo rule in that OU
Use the RDP rule under Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections a Allow Users to connect remotely using Remote Desktop Services.

3. Restart w1 w2 and make sure in the advanced firewall remote desktop tcp inbound rules are enabled on both machines to RDP into them

W1 >> W2
![image](https://user-images.githubusercontent.com/71150667/166132036-e8d90d99-1ab4-48f1-a1a8-13b4e8b89ea1.png)


W2 >> W1
![image](https://user-images.githubusercontent.com/71150667/166132509-61973f9e-3a65-4391-9669-46bfe86e94d6.png)
