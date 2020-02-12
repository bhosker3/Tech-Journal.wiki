* takes a wordlist and perform various manipulations on it
*  take the input words and generate all permutations and the acronym of the words (in order they appear in the file) before it applies the rest of the mangles
* it is configured to use special characters, mix cases, combine words, numbers, etc
* RSMangler Help Page: [rsmangler](https://tools.kali.org/password-attacks/rsmangler)

### Common Commands
* Use the original wordlist (**cat Adam.txt** |) and mangle words with a minimum length of 9 (**-m 9**) and maximum length of 12 (**-x 12**), output results as a file (**--file -**) and redirecting the results to a new wordlist (**> mangledAdam.txt**)
  * Cat Adam.txt | rsmangler -m 9 -x 12 --file -> mangledAdam.txt