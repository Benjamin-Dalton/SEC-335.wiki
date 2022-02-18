Ben Dalton
SEC-335
Spring 2022

# Notes
* Cewl options can be found here: https://www.kali.org/tools/cewl/  
> During this lab, I used the -d option that increases the depth of the word search performed by Cewl
> 
* RSMangler options can be found here: https://www.kali.org/tools/rsmangler/
> Make sure that the end of the file about to be mangled has only one line, no more no less  
> If the end of the document has more or less than one line, you will get an undefined method error
*   
## Commands used:
* nslookup 10.0.5.21 10.0.5.22
* cewl -d http://10.0.5.23/bios/frodo -w frodo.txt
* 