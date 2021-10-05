Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in:
* Privileged EXEC command: enable
* How to know you're in Privileged EXEC: Router#
* Global Configuration command: config t (or configure terminal)
* How to know you're in Global Config: Router(config)#
* Interface configuration mode: interface [specific interface/interface range] (i.e. interface ethernet 0 to edit ethernet 0)
* How to know you're in interface configuration: Router(config-if)#

How to set the Management IP of a switch
* This is done by assigning an IP address to the switch on the default VLAN interface (usually VLAN 1):
* Switch(config)#interface Vlan1
* Switch(config-if)#ip address 192.168.1.2 255.255.255.0
* Switch(config-if)#ip default-gateway 192.168.1.1
* Switch(config-if)#no shut
* Note: Change these addresses to reflect the addresses you will actually be using

How to save configurations from running to startup config
* Command is: copy running-config startup-config    (or abbreviated)
* Copy run start    
