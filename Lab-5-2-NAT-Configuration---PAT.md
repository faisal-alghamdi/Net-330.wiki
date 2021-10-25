> use the Router1 to be NAT device

* Configure Router Interfaces

`On Router 1: FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8`

`On Router 2: FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8`

Configure Routing 

On Router 1: Set the Default Route (or Gateway of Last Resort) to Router 2

ip route 0.0.0.0 0.0.0.0 30.0.0.2

> Configure PAT on Router 1

* Create Address Pool named "test"

`R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

* Create an access-list that defines which internal IP's can use the Public IP pool test

R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255


* assign pool and access rule for interface with Nat.

`R1(config)#ip nat inside source list 1 pool test overload`



To verify PAT 

on R1 Run this command `show ip nat translations` and i must see the NAT table 