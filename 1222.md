* > The serverpool is the default pool and cannot be removed so i will use this pool for VLAN 1 management. 


* I create DHCP pool for each of FacStaff, Student, Lab1, and Lab2 VLANs

![image](https://user-images.githubusercontent.com/60196040/138618179-5f17a297-631f-4df8-8176-c95837501ce0.png)

* >  IMPORTENT NOTE  `TO GET DHCP BROADCASTS FROM ALL VLAN 100,110,130,140 I MUST TELL THE ROUTER TO FORWARD THEM TO MY DHCP SERVER`

* here i did that for VLAN 100 and i have to repeat all that for all other VLAN.

![image](https://user-images.githubusercontent.com/60196040/138618902-ce30aac9-959b-4acf-bba8-fefa17ad6e85.png)


* After i finished the ip-helper proses i have to change all PCs gateway from static to DHCP. and now my devices should get DHCP address. 

![image](https://user-images.githubusercontent.com/60196040/138619051-32e4e08e-773d-4534-bf74-410d90c48c6a.png)




* lets my system try to ping each other.

![Lab3-2](https://user-images.githubusercontent.com/60196040/134841856-3e03dd47-bf44-46c8-a341-4cce2f24eb8d.PNG)
