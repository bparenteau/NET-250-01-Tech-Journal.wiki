#  Lab 13-1 Access Control List
## Commands to create a standard ACL on a Cisco switch, with an explanation of each option (for example, inbound vs. outbound)
Create a standard ACL with "ip access-list standard [name of list]".  
Fill the ACL with rules using the format "permit (allows packets with determined IP Address)/deny (Discards packets with determined IP/network address) [ip address/network address] [WILDCARD mask]"  
After completing your rules, add the rule "permit any" to allow communications from networks/address not specified earlier on.  
## Commands to create an extended ACL on a Cisco switch, with an explanation of each option (for example, inbound vs. outbound)
Create an extended ACL with "ip access-list extebded [name of list]".  
Fill the ACL with rules using the format "permit (allows packets with determined IP Address)/deny (Discards packets with determined IP/network address) [protocol] (specifies what protocol the rule is being applied to) [source ip address/network address] [source WILDCARD mask] [destination ip/network address] [destination WILDCARD mask] eq [port number] (if you want to apply the rule to a specific port, specify that port with eq and then the port number. This is optional, a port isn't needed)"  
After completing your rules, add the rule "permit ip any any" to allow communications from networks/address not specified earlier on.  
## How to apply an ACL to a switch interface
Once you have completed your ACL, enter the configuration mode for an interface (or VLAN on multilayer switches), and use the command "ip access-group [ACL name] in (applies ACL to inbound packets)/out (applies ACL to outbound packets".

# Lab 13-2 DHCP Snooping
## How to configure DHCP snooping on a switch
Turn on DHCP snooping with "(config)# ip dhcp snooping".  
Enable snooping on specific VLANs with "(config)# ip dhcp snooping vlan [vlan number]".  
Set the interface facing the DHCP server as trusted with "(config-if)# ip dhcp snooping trust".
## How to set the DHCP snooping rate limits on a switch
On the port you want to limit, enter "(config-if)# ip dhcp snooping limit rate [# of packets per second]"