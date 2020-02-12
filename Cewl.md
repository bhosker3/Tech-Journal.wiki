* ruby app which spiders a given url to specified depth and returns a list of words that can be used for passwords
* Used in lab with RSMangler and Hydra (Cewl > RSMangler > Hydra)
* Cewl Kali Page: [cewl](https://tools.kali.org/password-attacks/cewl)

### Common Commands
* Scan to a depth of 2 (-d 2) and use a minimum word length of 5 (-m 5), save the words to a file (-w docswords.txt), targeting the given URL (https://example.com)
  * cewl -d 2 -m 5 -w words.txt https://example.com


