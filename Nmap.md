* free and open source utility for network discovery and security auditing
* useful for tasks such as network inventory, managing service upgrade schedules, and monitoring host or service uptime
* uses raw IP packets in novel ways to determine what hosts are available on the network, what services (application name and version) those hosts are offering, what operating systems (and OS versions) they are running, what type of packet filters/firewalls are in use, and dozens of other characteristics
* Nmap cheat sheet: [nmap](https://www.stationx.net/nmap-cheat-sheet/)

### Common Commands
* Default Scan 
  * “Nmap 8.8.8.8”
* Scan hosts from a file
  * “Nmap -iL example.txt”
* Determine version of the service a port is running
  * “Nmap -sV 8.8.8.8”
  * -sV, -sV --version-intensity, -sV --version--light, -sV --version-all
* Enable OS detection, version detection, script scanning
  * “Nmap 8.8.8.8 -A”
* Port Specification (check cheat sheet)
  * “Nmap 192.168.1.1 -p 22”
* Remote OS detection using TCP/IP
  * “Nmap 192.168.1.1 -O” 
