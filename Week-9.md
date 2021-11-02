## Commands to enable "sticky" port security and to see port security info  
Switch(config)#interface range fastEthernet 0/x-y  
Switch(config-if-range)#switchport mode access  
Switch(config-if-range)#switchport port-security  
Switch(config-if-range)#switchport port-security mac sticky  
Switch(config-if-range)#switchport port-security max 1  
Switch(config-if-range)#switchport port-security vio shut  

## How to allow authorized machines to reconnect to the switch once a port has been shut down due to unauthorized access  
1. Enter conf mode for the specified port  
2. Enter `shutdown` (effectively turns off the port)  
3. Enter `not shutdown` (turns port back on)  
4. Reconnect authorized device to port  

## How to shut down a range of ports on a switch  
Switch(config)#interface range fastEthernet 0/x-y  
Switch(config-if-range)#shutdown  