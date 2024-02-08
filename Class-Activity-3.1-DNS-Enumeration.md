
# Portscanner2.sh Code Below:

           #!/bin/bash

           prefix=$1
           port=$2
           printf "%-15s %s\n" "IP Address" "Port #"
           for i in {1..254}; do	
	           timeout .1 bash -c "echo >/dev/tcp/$prefix.$i/$port" 2>/dev/null &&
		           printf "%-15s %s\n" "$prefix.$i" "$port"
           done


**This should be the results:**

<img width="488" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/60a18b28-0143-49db-953f-7ab0b5f1c135">


# Dns-resolver.sh code Below:

       #!/bin/bash

        prefix=$1
        dns=$2
        printf "%-23s %s\n" "IP Address" "Hostname :)"
        for i in {1..254}; do	
	        timeout .4 bash -c "nslookup $prefix.$i $dns" 2>/dev/null | grep "="
        done

This should be the results:

<img width="456" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/36807ca9-479c-4bc1-be8e-483176c14add">

# Reflection

             In Class Activity 3.1 on DNS Enumeration, I learned about techniques and tools for extracting information from DNS servers. First, I refined a Bash script to scan TCP port 53 across the 10.0.5.0/24 network to find DNS servers.
 I organized my code repository and created a script for DNS lookups based on network and server inputs.
 Using Nmap, I scanned for DNS servers and streamlined IP listing with simple commands. 
I explored Nmap's features to format outputs effectively. I also learned about zone transfers, extracting hostnames and IP addresses from resulting files. 





