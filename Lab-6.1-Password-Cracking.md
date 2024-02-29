## Deliverable 1: /etc/password & /etc/shadow Entries

Downloaded seclists:

         sudo apt install seclists

Then I used the "peregrin.took" account on the target (10.0.5.21) to become root and dump the last 3 entries of /etc/passwd with the command below:

         tail -n 3 /etc/passwd

And then the last 3 entries from /etc/shadow with the command below:

         tail -n 3 /etc/shadow

<img width="636" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/f20283ff-c163-4083-99ff-9cb099d3b358">

The info below just tells you a little about hash prefixs and where the salt's are: 🤟 

     The username comes first, then password after :

     The format for a password in the shadow file is "$id$salt$hashed"

     Might be rounds between $id and $salt

     $hashed ends at the :

     $salt and $hash can have /

     Below is the list of hash prefix's 😉 you're welcome:
     
     $1$ = MD5

     $2a$ = Blowfish

     $2y$ = Blowfish

     $5$ = SHA-256

     $6$ = SHA-512

The fields after the password entry can include, last password change, minimum, maximum, warn, inactive and expire.

## Deliverable 2: Hash Algorithm Research

This is the blurp I wrote for my submission but please feel free to use the hash prefix information I provided above: 😺 

<img width="648" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/9d9c4b87-438e-4ca8-9833-5f29e841f04d">

## Deliverable 3: Galadriel's Shadow Entry

The salt is underlined in red and the hash is underlined in blue. 

<img width="621" alt="image" src="https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/e06f96b3-7a12-4eef-8d7d-bf045a25b26d">

## Deliverable 4: Using John the Ripper(JtR)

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

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/a9d63bad-a4f6-4733-8930-530f641996af)

## Deliverable 5: Reverse Engineer the Shadow File with Python

Using python we can reverse engineer the shadow entry for the user boromir by using the command below:

Note: Write the command up until after sha512_crypt, press enter and continue from print: 😄  

        python3 -c "from passlib.hash import sha512_crypt
        print(sha512_crypt.hash('BoRomir2000Z',rounds=1000,salt='UvKLGar/VWtqFGCE'))"

The results should look something like this:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/0a51ef57-7eab-41cf-a806-9b5327881c50)

## Deliverable 6: Cracking the Passwords using Hashcat 🐱 

Great, so for this one we are using hashcat to crack a user's password; for this I will still be targeting all three of the users, but feel free to target other individuals and adjust your command accordingly:

Note: My rockyou.txt file disappeared from the share somehow, but thankfully I have made a copy and save it to my desktop, so that is why you see the file location change in the command below.

        hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /home/champuser/Desktop/rockyou.txt

The results should now be saved to the file, "cracked.txt" and should look something like this:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/a6adaf4c-6f66-4b6c-ae98-0ea2ca0a55c1)


Also here's a breakdown of the command above to help you understand what we just performed: 😄 ❤️ 

Breakdown of the hashcat command above:

-m 1800 = setting the hash type (1800 is SHA-512)
-a 0 = setting attack mode (0 is Straight)
-o cracked.txt = designate outfile name
unshadowed.txt = desginate infile name

## Deliverable 7: Hacker's Loot

Below is a table of all the passwords/users we have cracked for this ethhack class so far: ✌️ 

[EthHack User Password Loot - Sheet1.csv](https://github.com/IronMansDaughter/Eth-Hack---335/files/14441603/EthHack.User.Password.Loot.-.Sheet1.csv)



Username | Password | Service
-- | -- | --
gandalf.grey | gandalfrockyou | SSH
peregrin.took | 28Peregrin | SSH
bilbo.baggins | Frodo2013 | SSH
samwise.gamgee | Mallorn79 | SSH
boromir | BoRomir2000Z | SSH
galadriel | galadrielarwen111 | SSH
samwise | RosieRosie | HTTP
bilbo | Rivendell107 | HTTP
pippin | adminPippin | HTTP

## Reflection:

The lab proceeded smoothly, and any challenges encountered were minor syntax errors easily rectified. Once the correct syntax was applied, all commands functioned as expected, allowing for the successful completion of each task. This experience highlighted the importance of attention to detail in cybersecurity practices, as even small errors can impact the effectiveness of security measures. Overall, the lab provided valuable hands-on experience in password security and cracking techniques, reinforcing the significance of meticulousness and precision in cybersecurity operations.






