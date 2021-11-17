#  Hierarchical Internetworking Model [LINK](https://champlain.instructure.com/courses/1706964/files/198947563?module_item_id=82734919)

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


# Interior Routing with OSPF [LINK](https://champlain.instructure.com/courses/1706964/files/198947557?module_item_id=82734975)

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


# Exterior Routing with BGP [LINK](https://champlain.instructure.com/courses/1706964/files/198947569?module_item_id=82734993)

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



# Network Address Translation
> NAT Definition

• NAT is a method of remapping one IP address space into 
another.

> Why use NAT

• We’ve run out of public IPv4 addresses to assign!

• NAT can also provide some security!

> IP Masquerading

• In IP masquerading, the Private Source IP address that 
is changed into a Public address as the "new" source 
address of the outgoing IP packet.
oThis enables communication through the router only when the 
conversation originates inside the masqueraded network

• Masquerading routers keep stateful translation tables of 
each conversation to "remember" the original source 
address when packets return during this conversation.

• The translation tables are flushed after a defined period 
unless new traffic refreshes their state to prevent port 
exhaustion and free state table resources.

> Types of NAT

* Static NAT one-to-one IP mapping, port forwarding

* Port Address Translation many-to-one IP mapping, IP Masquerading

* Dynamic NAT many-to-many IP mapping

[NAT](https://champlain.instructure.com/courses/1706964/files/203353149?module_item_id=83742719)

# Zoning

> Reasons to Segment

• Reduce size of Broadcast Domains

• Restrict unnecessary traffic crossing long distance and/or 
slow links

• Conserve Public IP addresses with an organized NAT 
implementation

• Security!

> Least Privilege for Network Access Risk Matrix

![image](https://user-images.githubusercontent.com/60196040/142235488-c201661f-a662-47db-a89a-e57826712348.png)



> Router ACLs as Defense

* Routers- devices that “route” traffic between different 
networks (think Post Office)

* Can create routing rule to control which networks can 
communicate.

* Can create Access Control Lists (ACLs) to drop certain types of 
traffic

1- Spoofed addresses
2- Certain protocols

> Layer 4 Firewalls

• Device that controls traffic in and out of a network based 
on ruleset

• Rules based on Layer 3:

1- IP Addresses of both internal and external computers
• e.g. allow all external systems to 170.129 (Public).20.101
• Allow 153.104.15.6 to 170.129 (Public).118.112
• Allow 153.104.15.0/24 to 170.129 (Public).18.0/24
• Deny Any to 170.129 (Public).15.0/24
• And Layer 4 “Port Numbers”
2- Such as Port 80 (HTTP), 443 (HTTPS), 3389 (RDP)
• e.g. allow all external systems to 170.129 (Public).20.101 on port 80
• Allow 153.104.15.6:3389 to 170.129 (Public).118.112:3389
• Allow 153.104.15.0/24 to 170.129 (Public).18.0/24 on port 443
• Deny Any to 170.129 (Public).15.0/24 on port 3389

> Layer 7 Firewalls

• Newer Firewalls
• Can inspect entire packet – including the data

• Can set rules on layers 3 and 4 plus:

1-Info in the data such as URLs
2-Particular applications, regardless of ports
• Examples:
1-Allow port 80 (HTTP) but block Facebook 
2-Allow port 80 (HTTP) to 170.129 (Public).20.101 but block if 
URL contains “/admin.php”

> Network Zoning Goals

• Place all data center servers behind hardware firewall

• Simplify rulesets as much as possible:

1-Administrative access

2- Services

3-User access

• Quicker troubleshooting and incident response
• Improve intrusion prevention and monitoring
• Defense-in-depth


[network ZONING ](https://champlain.instructure.com/courses/1706964/files/208389935?module_item_id=84469745)