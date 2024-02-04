# NMAP Command and results:

                    sudo nmap -p 3389 10.0.17.138

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/e302524f-e5f6-4da4-a759-5bd17248c536)


# Command to initiate a RDP session:

                  xfreerdp /v:<Windows-10-IP-Address>

                  Ex. xfreerdp /v:10.0.17.138

When asked for the domain and password in order to initiate the session, you can find the domain on the other computer by using the command:

               %userdomain%

Use that domain and the password to the computer.

# Turn on File and Printer Sharing

This is for **Command Prompt**

           netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=Yes
 
# Command for OS Detection, Version Detection, Script Scanning and traceroute against the ports

           nmap -p 135,139,445,3389 -sV -A --traceroute 192.168.1.100

# Basic Port Scanning

The fundamental aspect of Nmap is port scanning, used to discover open ports on a target system. I initiated a basic scan on my Windows 10 machine:


               nmap <Windows-10-IP-Address>

# Extended Port Range Scan

To target specific ports, and to scan a range of ports:

              nmap -p 1-100 <Windows-10-IP-Address>

# Service Version Detection

Adding version detection with the -sV flag allowed me to identify specific service versions running on open ports:

              nmap -p 1-100 -sV <Windows-10-IP-Address>

# Aggressive Scan

For a more comprehensive scan, I used the -A flag for aggressive scanning:

              nmap -p 1-100 -sV -A <Windows-10-IP-Address>

# Script Scanning

To execute specific scripts, I utilized the --script option. For example, scanning for SMB-related information:

              nmap -p 135 --script smb-* <Windows-10-IP-Address>

# Reflection
Lab 2.2 about NMap commands allowed me to learn a lot about network scanning process. All my troubleshooting was resolved through google searching, but there weren't many issues for this lab. The main issue I encountered was the traceroute not working, but this was simply resolved by going into root. 



