Ben Dalton  
SEC-335 Notes  
4/14/2022  

Notes:
I used nslookup for determining the IP of gloin.shire.local  

nslookup gloin.shire.local 10.0.5.22  

In complete honesty, I made a guess for finding the foothold, I assumed that there was an admin portal, but I found it based on speculation

I found the spl injection format from this website: 
https://www.noobsec.net/sqli-0x02/
(Original code by Number of Columns in page)

Commands Used:  

> sudo nmap -A -sV  
I used this command to check for ports and additional info about gloin  
> ssh -vvv administrator@10.0.5.31  
I used this to connect to the server with ssh.  I didnt need the -vvv, but it was helpful in determining why my connections weren't working  

Reflection:

This lab was a great deal of trial and error, more so then I expected.  This probably should not have been the case considering our prior work, but it took me nearly 4 hours to get the url right.  I did not check, but the other service that gloin provided: the MS terminal services, I did not use at all.  I am unsure if that would have sped up the process, but I had no experience with it.