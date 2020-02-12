* parallelized login cracker which supports numerous protocols to attack
* makes it possible for researchers and security consultants to show how easy it would be to gain unauthorized access to a system remotely
* Hydra Kali Page: [hydra](https://tools.kali.org/password-attacks/hydra)

### Common Commands
* (HTTP Scan) Attempt to login as the root user (**-l root**) using a password list (**-P ~/Desktop/Lists/mangledAdam.txt**) with 4 threads (**-t 4**) on the given HTTP server (**http-get://192.168.4.246**)
  *  hydra -l agoldstein -P ~/Desktop/Lists/mangledAdam.txt -t 4 http-get://192.168.4.246
