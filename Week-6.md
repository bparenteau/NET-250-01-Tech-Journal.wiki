## How to define VLANs and to show the VLANs on a switch
* Assign a number between 2-4096 for each VLAN. Must be the same on each switch.
* Example of vlan definition from switch cli in config mode
> * switch1(config)# vlan 200
> * switch1(config-vlan)#name Sales
> * switch1(config-vlan)#exit
> * switch1(config)#
* Once vlans are defined, the command "show vlan brief" will display the VLAN database
## How to configure a range of interfaces
* (from config mode) interface range fastethernet 0/x-y
## How to configure access ports
* switchport mode access
* Then assign the proper VLAN id to those ports (e,g,): switchport access vlan 200
## How to configure trunk ports and allow all VLANs to access them
* switchport mode trunk
* switchport trunk allowed vlan all  (this will allow all defined vlans  on that switch over the trunk)