# Method 1: Ping Script

Ping script to discover live hosts in the range 10.0.5.2-50

        #!/bin/bash

        for i in {2..50}; do
            if response=$(ping -c 1 -W 1 10.0.5.$i | grep -oE 'from [0-9.]+' | awk '{print $2}'); then
                echo "$response" >> sweep.txt
            fi
        done

This script uses a loop to ping IP addresses from 10.0.5.2 to 10.0.5.50 and appends the responsive IPs to the sweep.txt file.

# Method 2: fping

Use fping to discover live hosts in the range 10.0.5.2-50

                fping -g 10.0.5.2 10.0.5.50 -a -q >> sweep.txt

This command uses fping to ping IP addresses from 10.0.5.2 to 10.0.5.50 and appends the responsive IPs to the sweep.txt file.

# Method 3: nmap

Use nmap to discover live hosts in the range 10.0.5.2-50

                  nmap -n -v -sn 10.0.5.2-50 | grep -oE '10.0.5.[0-9.]{1,3}$' >> sweep.txt

This command uses nmap to perform a ping scan on IP addresses from 10.0.5.2 to 10.0.5.50 and appends the responsive IPs to the sweep.txt file.

# Reflections

Tip: Ensure to use sudo with nmap commands to avoid issues with returning the expected results in the future. 

Other than that though, everything went smoothly.