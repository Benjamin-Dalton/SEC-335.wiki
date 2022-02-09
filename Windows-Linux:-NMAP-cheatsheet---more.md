##  Notes:
* The primary use of this document is the recreation of any command run during Lab 2.2  
* nmap XXXX.XXXX.XXXX.XXXX  
> -sV = probe open ports and return status and version   
> -p = port or port range  
> -A =  enables OS detection, version detection, script scanning and traceroute(SWISS ARMY KNIFE BABY)  
* In order to scan a port range, use -p combined with the range of ports like so:
> nmap 10.0.17.44 -p 1-6000
* Be wary of the OS guesses made by nmap during a scan.  Most of the guesses were close, but not quite there.  
* Ports 135, 139 and 445 can be opened by enabling "file and printer sharing" in addition to "Network Discovery"
* port 3389 is responsible for completing RDP connections, and be enabled through the control panel and system.  It requires admin priv.  
* In the event that RDP needs to be made to the Windows system, use remmina

## Reflection
I found this lab to easier than expected, but incredibly useful.  I have experience with using nmap to find ports on IoT devices at the Leahy center, so I had an easier time as a result.  However, I had not run nmap many times against windows or ever used remmina.  The biggest point of retention from this lab has to be the options for nmap, since I doubt I will never not use them in the future.  

Ben Dalton
SEC-335
2/8/2022