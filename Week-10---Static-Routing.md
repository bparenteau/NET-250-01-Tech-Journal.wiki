## How to set a static router using an exit interface rather than a next-hop IP  
ip route [network address] [netmask] [interface]  
  
Ex)
* ip route 192.168.10.0 255.255.255.0 s0/0/0
* ip route 192.168.70.0 255.255.255.0 fastEthernet0/1