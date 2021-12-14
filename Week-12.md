# Lab  12-1 Backing up and Upgrading Cisco Switches
## How to view the contents of the "flash" directory on a switch
From privileged mode (router#), use the command "dir flash:" or "show flash"
## How to use TFTP to copy an IOS image file from a switch to a server
Use the command "copy flash tftp" and then enter the following information:  
* Source Filename: Name of the .bin file (it's a very good idea to copy the name of this from the flash directory output)  
* Address of remote host: IP address of the destination server  
* Destination Filename: You can change the filename or just enter to keep the original one.
## How to set variables in ROMMON mode
variable_name = setting  
Ex: rommon 3 > IP_SUBNET_MASK=255.0.0.0
## How to use "tftpdnld" to retrieve an image file from a server
Before using tftpdnld, set the following ROMMON variables:  
* IP_ADDRESS :  IP address assigned to the router.  
* IP_SUBNET_MASK :- Must match with the subnet of TFTP Server.  
* DEFAULT_GATEWAY :- For this process it would be IP Address of TFTP Server.  
* TFTP_SERVER :- IP address of TFTP Server.  
* TFTP_FILE :- Exact name of IOS file. Name is case sensitive.
## How to specify what image a switch should boot from
From the router config mode, enter "boot system flash:[name_of_IOS-file]", using the ipbasek9 file that was copied. Then, save the config with "copy run start" and reload the router with "reload".

# Lab 12-3 Catalyst Switch - Basic BGP
## How to configure BGP on your router
Create a BGP instance using your router's AS# with "router bgp [AS#]"  
Establish a peering relationship with the command "(config-router)# neighbor [neighbor address] remote-as [neighbor's AS#]"  
Advertise your local networks with "(config-router)#network [network address] mask [subnet mask]", and repeat this command for each network. 
