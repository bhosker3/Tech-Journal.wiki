* Checks all NS records for zone transfers
* Enumerates DNS records for a domain (MX, SOA, NS, A, AAAA, SPF, TXT)
### Common Commands:
* Pointer Record lookup on domains
  * Help “dnsrecon”
* Target a domain
  * “dnsrecon -d chipotle.com”
* Search for Zone Transfers on domain
  *  “Dnsrecon -d chipotle.com -t axfr”
* Google enumeration (servers)
  * “dnsrecon -d chipotle.com -g”
