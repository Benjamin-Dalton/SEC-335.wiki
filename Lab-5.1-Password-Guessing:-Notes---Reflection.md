Notes:  
- CEWL commands run:  
- This is used to collect keywords from websites and exports them to a output file
> cewl -d <Number of jumps in directory> http://10.0.5.23/bios/frodo -w <Output file>
- RSMangler commands:  
- This command is used to generate password lists 
> rsmangler --file <Wordlist> -x <Maximum character length> -m <Minimum Character Length>  -l -s -e -i -p -u  -a --output <Output file name>
- Hydra Commands:
> hydra -l <Username/Nickname> -P <Location of wordlist> -s 80 -f <IP of destination> http-get(or ssh) <Directory being accessed>
- DIRB Commands:
> sudo dirb <IP Address>
Issues:  
- MAKE SURE THAT VPN IS ON BEFORE ACCESSING HOSTS IN 10.0.5.x  
> sudo wg-quick up wg0
> sudo wg
- Mangler will not work without a line at the end of the wordlist  
- Using SSH with Hydra will take MUCH LONGER than http  
- DIRB can be used with KALI wordlists in directory /usr/share/dirb/wordlists/vulns/****
> The Apache wordlist was used during this assignment


Reflection:  
The generation of passwords from this exercise are eye-opening, and an interesting look at password security requirements in organizations.  
While I can safely say that none of my passwords are as simple as the ones provided, there are many who have the same format.  the information that is contained within weak passwords can be super easily exploited.  Its hard to demand that employees or clients have a format for passwords, but the best way to avoid password hacking is using longer passwords to increase the time needed to mimic an actual password through brute force and increase symbol requirements with special characters.  Names, interests, jobs and generic nouns are all super easy to guess, and it makes an attack that much easier.