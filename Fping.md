* uses the Internet Control Message Protocol ( ICMP ) echo request to determine if a target host is responding
* differs from ping in that you can specify any number of targets on the command line, or specify a file containing the lists of targets to ping
* fping will send out a ping packet and move on to the next target in a round-robin fashion
* fping man page: [fping](https://fping.org/fping.1.html)

### Common Commands
* Generate a target list from supplied IP netmask
  * “Fping -a -g 192.168.7.0/24”
