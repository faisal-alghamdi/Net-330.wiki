
> Configure interfaces on Router 1 

![image](https://user-images.githubusercontent.com/60196040/138621198-e65b8d38-e252-4c51-b38c-36a0b38580f9.png)

 * I run 

Router>enable

Router#configure terminal

Router(config)#hostname R1

R1(config)#interface fastethernet 0/0

R1(config-if)#ip address 10.0.0.1 255.0.0.0

R1(config-if)#no shutdown

R1(config-if)#exit

R1(config)#interface serial 0/0/0

R1(config-if)#ip address 20.0.0.2 255.0.0.0

R1(config-if)#no shutdown

R1(config-if)#exit



> Configure Interfaces on Router 0 

![image](https://user-images.githubusercontent.com/60196040/138621286-ff301076-7131-423b-ae30-f5d7d6c74567.png)

 * I run 

Router>enable

Router#configure terminal

Router(config)#hostname R0

R0(config)#interface fastethernet 0/0

R0(config-if)#ip address 30.0.0.1 255.0.0.0

R0(config-if)#no shutdown

R0(config-if)#exit

R0(config)#interface serial 0/0/0

R0(config-if)#ip address 20.0.0.1 255.0.0.0

R0(config-if)#clock rate 64000

R0(config-if)#bandwidth 64

R0(config-if)#no shutdown

R0(config-if)#exit


> Configure Routing 

ON R1 `R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1`

ON R0 `R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2`

> add direct route to 10.0.0.2 from the  30.0.0.0/8 network.

Configure Static NAT on Router 1

on R1 

R1(config)#interface fastEthernet 0/0

R1(config-if)#ip nat inside

R1(config-if)#exit

R1(config)#interface serial 0/0/0

R1(config-if)#ip nat outside

R1(config-if)#exit

Create the Static Rule 

On R1 i run `R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1`


Done