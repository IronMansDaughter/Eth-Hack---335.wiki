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
 