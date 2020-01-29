* free and open source utility for network discovery and security auditing
* useful for tasks such as network inventory, managing service upgrade schedules, and monitoring host or service uptime
* uses raw IP packets in novel ways to determine what hosts are available on the network, what services (application name and version) those hosts are offering, what operating systems (and OS versions) they are running, what type of packet filters/firewalls are in use, and dozens of other characteristics
* Nmap cheat sheet: [nmap](https://www.stationx.net/nmap-cheat-sheet/)

### Common Commands
* Default Scan 
  * “nmap 8.8.8.8”
* Scan hosts from a file
  * “nmap -iL example.txt”
* Determine version of the service a port is running
  * “nmap -sV 8.8.8.8”
  * -sV, -sV --version-intensity, -sV --version--light, -sV --version-all
* Enable OS detection, version detection, script scanning
  * “nmap 8.8.8.8 -A”
* Port Specification (check cheat sheet)
  * “nmap 192.168.1.1 -p 22”
* Remote OS detection using TCP/IP
  * “nmap 192.168.1.1 -O” 
* Scan range of hosts using TCP SYN on port 80
  * "nmap 192.168.4.241,243,246 -PS80"
* Limited OS detection on range of hosts 
  * "nmap -O --osscan-limit 192.168.4.241-243"
* Comprehensive port scan (1-10,000) from hosts within the IP.txt file
  * "nmap -iL IP.txt -p 1-10000 -sV"
