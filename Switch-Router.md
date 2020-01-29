## Useful Commands
* configure multiple ports at one time
  * (config)interface range FastEthernet 0/x-y
* define the vlan for a 11 ports in the range
  * (config-if-range)switchport access vlan x 
###
* turn on routing on multilayer switches
  * (config)ip routing
* go to vlan interface config mode for vlan 100
  * (config)interface vlan 100
* set the ip address of 10.25.100.1 for vlan 100 on a routing switch
  * (config-if)ip address 10.25.100.1 255.255.255.0