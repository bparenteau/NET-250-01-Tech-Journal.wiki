## How to define VLANs and to show the VLANs on a switch
* Assign a number between 2-4096 for each VLAN. Must be the same on each switch.
* Example of vlan definition from switch cli in config mode
> * switch1(config)# vlan 200
> * switch1(config-vlan)#name Sales
> * switch1(config-vlan)#exit
> * switch1(config)#
* Once vlans are defined, the command "show vlan brief" will display the VLAN database
## How to configure a range of interfaces
## How to configure access ports
## How to configure trunk ports and allow all VLANs to access them