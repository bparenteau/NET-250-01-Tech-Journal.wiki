# Lab 14-1 SNMP and SYSLOG
## Commands to set the Read-Only and Read-Write community string names
### Read-Only:
(config) # snmp-server community [password] RO
### Read-Write:
(config) # snmp-server community [password] RW
## How to GET and SET settings via SNMP
On the SNMP Management Station, go to the MIB Browser.  
Click on "Advanced", and fill out information for the router you wish to interact with using the RO and RW passwords set earlier, set the version for SNMP to v3, and hit OK. 
Once this info is filled out, expand the MIB tree and navigate to your desired setting, and select the GET operation to get information.  
Once you have information pulled up, you can change the operation to SET, change what you want to, and then hit OK and GO.
## How to configure SYSLOG on a router
From the CLI on the router, enter "logging [IP address of SYSLOG server]".  
Then, enter "logging trap [level]", choosing a level number depending on what information you want.  
Finally, enter "logging console" and "logging buffered".  
Use the command "show logging" to show the configured logging seetings.