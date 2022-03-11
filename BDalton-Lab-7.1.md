Ben Dalton

### Notes:  
* PLEASE LEAVE MORE TIME TO CRACK SALTS
* When accessing an FTP system without credentials, the get command will not work
* CAT command does not work over ftp since the file would have to be transferred to be read anyway
* Kali has a couple of php files that can be used for making backdoors in insecure systems:
> Check out /usr/share/webshells/php for more  

### Commands Run:  
> nmap 10.0.5.1 10.0.5.1  
> curl http://10.0.5.25/index.php  
> ssh peregrin.took@10.0.5.25  
> ftp 10.0.5.25  
> get <Filename>  
> cd /uploads  
> MySQL -u root -p <Password>    
> hashcat -m 12100 pippin.txt -w 4 -a 0 stuff2.txt(Wordlist)  

### Reflection:  

I am thankful that the admin in this scenario was as lax as he was since I completely underestimated just how long it would take to crack the user credentials.  It is critical when deploying a new service or system in a environment to check for files and pages that are left over during the creation time of the file. My biggest regret during this exercise was using video 2 to complete the last section of the lab.  