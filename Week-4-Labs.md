# Lab 4-1
## Commands to show spanning-tree info
* `show spanning-tree` is used to show the root ID and bridge ID of a switch

## How to use Simulation Mode and protocol filters in Packet Tracer
* To enter Simulation Mode, click on the button in the bottom right that says "Simulation Mode"
* While in Simulation Mode, a list of protocols being shown is present at the bottom of the Simulation Panel. You can click on "Show All/None" to toggle if all or no protocols are shown, and "Edit Filters" can be used to choose individual protocols

# Lab 4-2
## Command(s) to display port STP status/state
* `show spanning-tree detail` 
## How to identify root bridge
* The root bridge has the highest priority and/or has a MAC address matching that of the Root ID 
## How to display VLAN interface MAC addresses
* `show int vlan[VLAN NUMBER]`

# Lab 4-3
## Command used to set a switch to be a root bridge
* spanning-tree vlan 1 root primary
## Command used to set a switch to be a secondary root bridge
* spanning-tree vlan 1 root secondary
## Command to set up PortFast on a switch
* spanning-tree portfast