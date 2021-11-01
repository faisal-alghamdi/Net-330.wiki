
set the ip address for all port 
![image](https://user-images.githubusercontent.com/60196040/139605975-941c4373-a410-41d7-881e-04142060621c.png)

after seting the ip address
![image](https://user-images.githubusercontent.com/60196040/139605949-f5e0ffbe-ee7d-4c59-8174-2ef85037db35.png)



I `Set default route 0.0.0.0 0.0.0.0 to 192.168.2.1` 

I `default-information originate` in OSPF config to send default route to other routers in the area

I `redistribute ospf 1` in BGP config to advertise all of the Foster 202 Co routes