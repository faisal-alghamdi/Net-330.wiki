# Hierarchical Internetworking Model

> Access(Edge) Layer

• End-stations and servers connect to the enterprise at the access layer.

• Access layer devices are usually commodity switching platforms (aka 
switches and wireless access points, and may or may not provide layer 3 
switching services. 

• This layer is also called the desktop layer because it focuses on connecting 
client nodes, such as workstations to the network.


> Distribution Layer

• The distribution layer is the smart layer in the three-layer model.

• Routing, filtering (firewalling), and QoS policies are managed at the 
distribution layer. 

• Distribution layer devices also often manage individual branch-office WAN 
connections. 

• Typically handled by Multi-Layer switches (aka – switches that route)


> Core Layer

• The core network provides high-speed, highly-redundant forwarding 
services to move packets between distribution-layer devices in different 
regions of the network.

• Core switches and routers are usually the most powerful, in terms of raw 
forwarding power, in the enterprise;

• Core network devices manage the highest-speed connections, such as 10, 
40, or 100 gbps.

• AKA – the network backbone

> Border Layer

• Simply – the network devices that connect an enterprise network to the 
Internet

• Routers, border firewall, border load balancers, border IPS and other security 
devices
> Devices used at the Different Layers

![image](https://user-images.githubusercontent.com/60196040/142223893-f3642de1-469e-4e2e-ab35-7924a3db4c58.png)


# Interior Routing with OSPF

> Routing vs Forwarding

• Routing = building maps 
and giving directions

 Forwarding = moving 
packets between 
interfaces according to 
the “directions”



> IP Routing - Longest Match

> IP Forwarding

• Router decides which interface a packet is sent to

• Forwarding table populated by routing process

• Forwarding decisions:

- destination address

- class of service (fair queuing, precedence, others)

- local requirements (packet filtering)

• Forwarding is usually aided by special hardware

> Routing Tables and Forwarding Tables

![image](https://user-images.githubusercontent.com/60196040/142227269-ee1e577e-5a31-487d-bff0-7d432e53a025.png)

> IGP vs EGP

* Routers use “routing protocols” to exchange routing information with each other

 `IGP is used to refer to the process running on routers inside an organization’s network`

 `EGP is used to refer to the process running between routers bordering directly connected ISP networks`

 `What Is an IGP?`

• Interior Gateway Protocol

• Within an Organization

• Carries information about internal infrastructure prefixes

• Two widely used IGPs: OSPF / ISIS


`What Is an EGP?`

• Exterior Gateway Protocol

• Used to convey routing information between Organizations

• De-coupled from the IGP

• Current widely-use EGP is BGP (Border Gateway Protocol)


`Why Do We Need an EGP?`

• Scaling to large network
1 Hierarchy
2 Limit scope of failure

• Define Administrative Boundary

• Policy

1 Control reachability of prefixes
2 Merge separate organisations
3 Connect multiple IGPs


> Dynamic IGP Types

Distance Vector

• Routers send out broadcasts/multicasts with their routing table

• Other routers listen, and update their tables accordingly

• Typically send tables every 30-60 seconds

• Routing preference is based solely on Hops (how many routers between 
networks)

• Noisy (lot’s of broadcasts), slow to converge, does not scale to large or 
complex networks

• RIP v2 is common example


> OSPF Basics

• Does not use a transport protocol (UDP or TCP) \ It is its own layer 4 – IP Protocol  89

• Uses “Area” to determine which routers listen/talk to each other

• Can just be one, or many if you have a large network


> OSPF Area

• Area: Must be the same among all routers that need to share info within a particular instance


# Exterior Routing with BGP

> Autonomous System

• An autonomous system (AS) is:

1 A collection of connected Internet Protocol (IP) routing prefixes

2 under the control of a single administrative entity (e.g. company, 
university, ISP)

3 that presents a common, clearly defined routing policy to the Internet.

> AS Numbers

• A unique ASN is allocated to each AS for use in BGP routing.

• AS numbers are important because the ASN uniquely identifies each (aggregated) network on the Internet.

• IANA handles AS number assignments

• Until 2007, AS numbers were defined as 16-bit integers, which allowed for a maximum of 65536 assignments

• Now, registries can hand out 32 bit AS numbers (over 4 billion)

![image](https://user-images.githubusercontent.com/60196040/142232323-130e2ba1-b241-482e-b961-36473c4fab57.png)


> BGP General Operation

• BGP neighbors, called peers, are established by manual 
configuration between routers

• Creates a TCP session on port 179. 

• A BGP speaker sends 19-byte keep-alive messages every 60 seconds 
to maintain the connection.

• Among routing protocols, BGP is unique in using TCP as its transport 
protocol. 
 
- Others are their own layer 4 protocols

> BGP Peering

• So, organizations must “peer” with their ISP(s) and other networks 
with which they share an external link.

• This allows for multi-homed networks (aka multiple connections to 
the Internet).

• Your AS will be advertised through your multiple peers – this 
allows multiple paths to your IP networks from the Internet

• Other routers pick the best “path” to your network

> Path Vector Protocol vs. Distance Vector Protocol

• Distance Vector Protocols
1- Like RIP - use ”distance” as a route selection metric 
2- Routing table includes how many hops/routers to a remote network
3- Only knows IP of next router – not the full path to destination

• Path Vector Protocols – Like BGP

1- Routing table includes the “path” of AS numbers to get to remote 
netwworks



> BGP Best Path Algorithm

• BGP Best Path Selection Algorithm is used to choose and install 
the best routes into the router’s routing table. 

• The full Internet BGP routing table includes over 400,000 routes
 
• BGP router can receive numerous copies of those routes from 
various providers

• So, it has to compare the multiple routing tables and choose the 
optimal route on the router.

> General Steps to Configure BGP

3 Steps
1. Create BGP instance

2. Identify peer neighbors by IP address

3. Identify any networks that the router is responsible to advertise


[BGP](https://champlain.instructure.com/courses/1706964/files/198947569?module_item_id=82734993)

# Network Address Translation
* NAT Definition
* Why use NAT
* IP Masquerading
* Types of NAT


# Zoning

> Reasons to Segment
* Least Privilege for Network Access Risk Matrix
* Router ACLs as Defense
* Layer 4 Firewalls
* Layer 7 Firewalls
* Network Zoning Goals