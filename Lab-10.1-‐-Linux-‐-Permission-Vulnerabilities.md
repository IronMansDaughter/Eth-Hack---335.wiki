# Lab 10.1 - Linux - Permission Vulnerabilities

# Deliverable 1:

Ok so first this is first you are going to want to make a directory in the path `/sec335/week10`

Then you are going to want to program the effective_user.c file the way the professor posted in the lab, mine looked like this:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/2613c21d-b3a9-4b96-9511-1ecc7df8c539)

Then do the commands like in this screenshot:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/f9b8bed9-9c4b-4186-8957-776a45492c29)

# Deliverable 2: 

Use the following command to see the file's stats and permissions attached to it:

          stat effective_user

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/06f7a497-ee4c-4016-a124-95e63574fa9d)

# Deliverable 3:

Next we are going to change the ownership of the file and then adding the SUID bit to the program with the second command below:

          sudo chown root:root effective_user.c

          sudo chmod u+s effective_user.c

This is what it should look like, see screenshot below:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/cabdbec4-7671-4b73-ba87-20f094233a36)


# Deliverable 4:

Next use the command to find programs with the SUID bit:

        find / -perm -4000 2>/dev/null

Results should look like this:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/6106a5f8-ffaa-4e2d-9282-1db83e04a4fb)


# Deliverable 5:

For this one the professor wants us to hunt down a suid program has been hidden on rocky (10.0.17.200) and the name will start with a 'b'.

so login into 10.0.17.200 with your creds and then you're all set(Ex. janelle.fisher@10.0.17.200).

So since he gave us the hint that it starts with 'b' we can use the following command to filter it out with grep and the "-P" flag (Perl-compatible regex):

         find / -perm -4000 2>/dev/null | grep -P '/(?!.*/)b.*'

Results should look like this:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/a07bdba3-fd2b-4ab0-a9c6-875ca1f6bcac)


# Deliverable 6:

Create a file with nano - /etc/test.txt

Then the command and results in order to change permissions and find the file should look like this:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/9b01ee33-58a6-4e8d-b4f1-ea468030c96e)


# Deliverable 7:

For this task we need to hunt down a world writable file has been hidden on rocky and it starts with 's'.

So quickly ssh back onto the 10.0.17.200 machine and then you this machine to find the file that starts wit 's'.

         find / -type f -perm -o+w -name 's*' 2>/dev/null

The results should look like this:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/9903d567-4630-4467-bca4-5363478b8df4)

