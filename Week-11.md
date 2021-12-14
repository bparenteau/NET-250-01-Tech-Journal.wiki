# Lab 11-1 Multilayer Switches in Packet Tracer 
## How to enable routing on a multilayer switch 
Use the command ` ip routing ` from global config. 

## How to create a virtual interface on a multilayer switch and assign it an IP address 
(config)#interface vlan [vlan number]  
(config-if)#ip address [host ip address] [subnet mask] 

## How to set a default route on a router 
(config)#ip route 0.0.0.0 0.0.0.0 [next hop ip address] 

# Lab 11-2 Catalyst Switch - DHCP and Routing
## How to create and configure a DHCP pool on a multilayer switch 
(config)# ip dhcp pool [pool name]  
(dhcp-config)# network [network address] [subnet mask]  
(dhcp-config)# default-router [default router address]  
(dhcp-config)# lease [days] [hours] 

## How to configure OSPF routing on a multilayer switch 
(config)# router ospf [process number]  
(config-router)# network [network address] [WILDCARD mask] area 0
