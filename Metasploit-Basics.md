Ben Dalton  

### COMMANDS USED:  
  
mfsconsole - Starts Metasploit  

show options - shows current exploit configuration  

use exploit <Exploit> - selects exploit from metasploit  

-c "import pty; pty.spawn('/bin/bash')" - creates terminal once inside shell  

shell - creates shell  

sysinfo - display system information  

### OPTIONS SET:  
  
RHOSTS - set to IP of target(10.0.5.28 for nancurnir)  
LHOSTS - IP address of listening device(10.0.99.122 for kali on wireguard)  
target - Target selection(left as automatic)  
TARGETURI - Target location on victim device(\phpmyadmin\ from prior lab)  
USERNAME/PASSWORD - username and password on target(gandalf/gandalfrockyou from prior lab)  

### Why select the exploit:  

During the last lab, I leveraged root control using a python script I found on exploitdb,  
 which was also present on metasploit.  The only configuration change was using a listening  
port and address for my own computer.
  
### Reflection: 
  
The use of metasploit has completely changed my perception of pentesting.  It is simultaneously nice  
 to have so many scripts at my disposal as it is tempting to use them.  This framework provides a simple  
way to run exploits, and the program gives clear errors when something is wrong.  I would be lying however,  
if I didnt make selections with my comprehension of the programs in mind.  I just trusted that they worked without  
paying any attention to why.  While I feel accomplishment for the work to gain a foothold, its only owed to the  
people who actually made the programs and understand the exploits.  