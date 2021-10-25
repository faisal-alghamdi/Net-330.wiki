
* The first things with this lab i should have the `Subnet table.`

![image](https://user-images.githubusercontent.com/60196040/134842072-6931128b-eedd-4907-a0ec-4a1cb35555a2.png)



* This is my `The Network map` Border/Distrabution, core and edge boundaries 

![image](https://user-images.githubusercontent.com/60196040/134842218-a363784f-307b-4692-ab81-da743bc5deac.png)


 Configure North Wing Edge Switch

from CLI

>  `Switch(config-if)#interface vlan 100`

>  `Switch(config-if)#ip address 10.10.12.1 255.255.254.0`


![image](https://user-images.githubusercontent.com/60196040/134936246-edef46c1-58fd-4ab4-9691-4d728be9a350.png)



>  `Switch(config-if)#interface vlan 110`

> `Switch(config-if)#ip address 10.10.14.1 255.255.254.0`


![image](https://user-images.githubusercontent.com/60196040/134936890-bae9ec5e-d736-4d35-976a-07ef19094f0c.png)

>  `Switch(config-if)#interface vlan 140`

> `Switch(config-if)#ip address 10.10.10.1 255.255.254.0`


![image](https://user-images.githubusercontent.com/60196040/134938298-da29dc42-32d5-4cf6-82dd-7302fb519429.png)



* Configure DHCP Server


> from here i Run all this command  ( On Hospital Router CLI)

![image](https://user-images.githubusercontent.com/60196040/138620077-261365e4-84f0-4316-bba0-2cbedc8df0bf.png)



`Switch(config)#interface vlan 1`


`Switch(config-if)#ip helper-address 10.10.17.2`



`Switch(config)#interface vlan 130`

`Switch(config-if)#ip helper-address 10.10.17.2`



`Switch(config)#interface vlan 110`


`Switch(config-if)#ip helper-address 10.10.17.2`



`Switch(config)#interface vlan 100`


`Switch(config-if)#ip helper-address 10.10.17.2`



`Switch(config)#interface vlan 140`


`Switch(config-if)#ip helper-address 10.10.17.2`


* Configure DNS

from here i Configure the DNS 

![image](https://user-images.githubusercontent.com/60196040/138620022-7646c86d-9020-47d2-8075-6be06d678817.png)





