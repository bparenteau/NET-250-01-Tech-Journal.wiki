## How to set a password for 'enable' on a switch
* enable password [password]
## How to set a username for remote switch logins
* username [user] privilege 15 password 0 [password]
## How to enable SSH access on a switch
* Generate a key with ` crypto key generate rsa `
* ip ssh authentication-retries 3
* ip ssh time-out 120
## How to configure LINE (remote connections via telnet/ssh) and CONSOLE access (through console cable)
* (config)# line con 0
* (config-line)# password [password]
* login local
* exec-timeout 0 0
* logging synchronous
* line vty 0 15
* transport input ALL
* do wr

## How to show the MAC address table on a switch
* show mac address-table