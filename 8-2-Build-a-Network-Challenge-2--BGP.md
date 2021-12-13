
I `Set default route 0.0.0.0 0.0.0.0 to 192.168.2.1` 

I `default-information originate` in OSPF config to send default route to other routers in the area

I `redistribute ospf 1` in BGP config to advertise all of the Foster 202 Co routes

BGP routing for ISPs, Partner, Customer and external Foster 202

Define router instance

router bgp AS_Number_for_Router

Identify peers 

(config-router) neighbor ip_of_peer remote-as as-number_of_peer

Advertise Networks within that AS

Example: (config-router) network 10.10.52.0 mask 255.255.255.0

192.168.1.0/30 is in AS 1010

192.168.3.0/30 and 192.168.4.0/30 are in AS 2054

........................................

1. Define router instance

o router bgp AS_Number_for_Router

o router bgp 1010

2. Identify peers

o (config-router) neighbor ip_of_peer remote-as as-number_of_peer

o (config-router) neighbor 192.168.1.2 remote-as 2352

3. Advertise Networks

o (config-router) network 10.10.52.0 mask 255.255.255.0

To advertise networks shared through OSPF – the following 
command must be included in BGP config

• “redistribute ospf instance_numberI”


