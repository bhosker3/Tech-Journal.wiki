* an information gathering tool designed for extracting metadata of public documents (pdf,doc,xls,ppt,docx,pptx,xlsx) belonging to a target company
* perform a search in Google to identify and download the documents to local disk and then will extract the metadata with different libraries like Hachoir, PdfMiner? and others
* with the results it will generate a report with usernames, software versions, and servers or machine names that will help Penetration testers in the information gathering phase

### Common Commands
* Help
  * "metagoofil -h"
* Extract public pdf, doc, and ppt files from target.com (limited to 200 searches and 5 downloads), save the downloads to "/root/Desktop/metagoofil/" and output results to "/root/Desktop/metagoofil/result.html"
  * “metagoofil -d target.com -t pdf,doc,ppt -l 200 -n 5 -o /root/Desktop/metagoofil/ -f /root/Desktop/metagoofil/result.html
