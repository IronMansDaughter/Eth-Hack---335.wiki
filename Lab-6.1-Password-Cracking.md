**Deliverable 1**

Downloaded seclists:

         sudo apt install seclists

Then I used the "peregrin.took" account on the target (10.0.5.21) to become root and dump the last 3 entries of /etc/passwd with the command below:

         tail -n 3 /etc/passwd

And then the last 3 entries from /etc/shadow with the command below:

         tail -n 3 /etc/shadow

<img width="636" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/f20283ff-c163-4083-99ff-9cb099d3b358">

**Deliverable 2**

<img width="648" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/9d9c4b87-438e-4ca8-9833-5f29e841f04d">

**Deliverable 3**

The salt is underlined in red and the hash is underlined in blue. 

<img width="621" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/e06f96b3-7a12-4eef-8d7d-bf045a25b26d">

**Deliverable 4**

Update Package List:

         sudo apt update

Install John Package:

         sudo apt install john

unshadow command to create a usable file for John the Ripper (JtR):

         unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt

Your new unshadowed.txt file should look something like this:

<img width="1078" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/c403bd9e-7210-4be9-8df0-17d994ebf546">

Then use the following JtR command to crack the file hashes (rockyou wordlist):

         john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt

The results should look something like this:

<img width="840" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/55692526-1522-436c-a96d-0ec3f27054c0">


