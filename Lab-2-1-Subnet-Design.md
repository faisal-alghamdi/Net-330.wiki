###   `IP Table`


![image](https://user-images.githubusercontent.com/60196040/133910111-82af6e70-6857-48b6-83bc-56cc8d934261.png)

> Assign FacStaff PC's IP's from VLAN 100 ( I have to be make sure netmask and gateway are correct)`

> Assign Student PC's IP's from VLAN 110`

> Assign Lab PC's appropriate IP's`


![image](https://user-images.githubusercontent.com/60196040/132726590-6fb4ade6-5c2b-4f42-af88-6e8fd77c13f0.png)

Frist use copper cable to connect all device together

> All edge switches assigned VLAN 100 (FacStaff) on ports 4-12
 
> All edge switches assigned VLAN 110 (Student) on ports 13-20

> East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24

> West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24
 
![image](https://user-images.githubusercontent.com/60196040/133016045-5fe4a06d-500f-477a-8675-120e4eb59722.png)




2

![image](https://user-images.githubusercontent.com/60196040/132727392-7353d589-d8cf-40a5-b34e-ee30c932cd31.png)

`configure edge switches`

![image](https://user-images.githubusercontent.com/60196040/133910292-4fb45f76-5314-44cd-a855-7c745d576dc1.png)


`Add vlans to the vlan database`

`100 and 110 to all`

`130 (Lab1) in East-02 switch only`

`140 (Lab2) in West-02 switch only`

![image](https://user-images.githubusercontent.com/60196040/133910344-f8eee1f2-5fa0-4ddd-a388-d32d03dc9c92.png)




![image](https://user-images.githubusercontent.com/60196040/132727933-ea3bcc75-0ba6-41a3-a1b1-e28caf208443.png)

`Useful Commands (let's you configure multiple ports at one time)`

![image](https://user-images.githubusercontent.com/60196040/133910492-25074300-d803-4070-b51c-0a42aae58397.png)




![image](https://user-images.githubusercontent.com/60196040/132728186-af5721c6-e115-45e3-b33b-7c2872bc2d83.png)

`Configure Trunking`

Add vlans 100, 110, 130, and 140 to the vlan database on Core Switches

Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate vlans


`Configure trunk ports for Edge switches`

Configure FastEthernet 0/1 as trunk port for the appropriate vlans

![image](https://user-images.githubusercontent.com/60196040/133910672-d691af6c-a460-4fea-91f7-d787caeadcb7.png)



![image](https://user-images.githubusercontent.com/60196040/132728622-ea9f33da-1c8e-4f37-b9dd-872a7ee3c144.png)

`Connect Edge Switches to Core`

 Create Cross-over cable connection between edge switch and core switch trunk port

![image](https://user-images.githubusercontent.com/60196040/133910715-0e83a9a4-033c-4b36-84c0-e6a5a0fe339a.png)



![image](https://user-images.githubusercontent.com/60196040/132728823-82df2e64-662c-474c-8f73-a5aaebfe700a.png)


`Enable Routing`

The Core Switches are multi-layer and can route

We will use the EAST-Core Switch as the Router

Enable routing on the the East-Core Switch

Assign the router addresses from the table in step 1 to:

VLANs 100,110,130, 140 to East-Core



![image](https://user-images.githubusercontent.com/60196040/132729074-7df9bc3f-3377-46fe-a6bf-80bdf69a649c.png)

`Useful Commands`

![image](https://user-images.githubusercontent.com/60196040/133910744-37d56d44-305c-4869-b685-ef8c8c30074f.png)



![image](https://user-images.githubusercontent.com/60196040/132729430-5271dbfd-43b4-4be3-8b8d-2afa4fbc9d8e.png)

`Configure East-West Trunk`

Configure Gigabit Ethernet 0/1 on both East and West core switches as trunk ports for defined vlans
Copper "cross-over" connector to connect those trunk ports
