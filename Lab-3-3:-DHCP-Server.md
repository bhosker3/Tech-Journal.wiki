## Process
* Rename DHCP servers
* Under _Services_ tab, enable DHCP
* Change the Start Address of _serverPool_ to 100 in the last octet
  * _serverPool_ is the deafult pool and should be used for the Management VLAN
* Create Server pools for every VLAN 
  * Default gateway is the router address for that VLAN
  * Leave DNS as 0.0.0.0
  * Start IP address -the first IP that you want to assign (start at 20,50, or 100)
  * Leave TFTP at 0.0.0.0
* Add workstations to the correct VLANS
* Tell the router to forward DHCP broadcasts to your DHCP server
  * enable > config t > interface vlan (VLAN number) > ip helper-address (DHCP Server IP)
  * Do this for each vlan 
