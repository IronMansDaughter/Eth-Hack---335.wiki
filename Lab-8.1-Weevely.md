# Creating a Backdoor with Weevely on the Target: Pippin

**Deliverable 1:** Provide a screenshot that shows the relevant tcp stream similar to the one below.  Create a capture filter on port 80 when you do so.

Run Wireshark and do the `tcp.port == 80` filter to only get the port 80 traffic.

Go to the simple-backdoor.php on your kali box on google:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/7db7f2c8-f27a-4e4f-8e0e-115da3879cde)

Great and now your should have produced traffic in wireshark and now all you need to do is `follow` the `tcp stream` in order to see the output:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/13179b02-d7c8-49e5-bacf-027ed767f27a)

**Deliverable 2:** Investigate weevely (a tool in kali). Create a php agent that is uniquely named, upload the agent to pippin and carry on a session similar to the one shown in the screenshot.  Provide a screenshot of your session.

Aight so on the kali box were going to use weevely to generate a PHP backdoor:

        weevely generate topsecret ./fisher.php

Next use ftp to put the backdoor on our target aka Pippin:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/4d89d8cd-f2b4-428b-9d64-67cbaec3df51)

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/0256d599-05b5-45a0-9238-ce81269c2ffc)

Once you put the backdoor on the target(Pippin), you can now start a weevely session with this command:

        weevely http://10.0.5.25/upload/fisher.php topsecret

The session results should look like this(this is what you need for the screenshot deliverable):

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/d9af93ce-063f-4e46-8ba7-e78a3f4ce140)

**Deliverable 3.** Provide a screenshot similar to the one below that displays the encoded tcp stream from a weevely dump of /etc/passwd. Make sure to use a capture filter of port 80, to limit traffic.

For this just get Wireshark out again and find the packet that will show the weevely session by finding the packet, following the tcp stream and then putting the results next to the results from the other tcp packet from deliverable 1:

Results should look something like this:

![image](https://github.com/IronMansDaughter/Eth-Hack---335/assets/90567442/6856d5a2-5a34-4c38-8f94-ede8027ad71f)


# Reflection:

This lab was very beneficial because it provided hands-on experience comparing traditional webshells with the more advanced Weevely tool. Through this assignment, I gained insights into the detectability and effectiveness of different webshell types. While traditional webshells like simple-backdoor.php are effective but easily detectable by basic IDS/IPS systems due to their lack of stealthiness, Weevely emerged as a more sophisticated and covert tool, utilizing encryption and obfuscation techniques to evade detection. The practical exploration of creating unique PHP agents, establishing sessions, and analyzing TCP streams highlighted the importance of staying updated with evolving cybersecurity tools and techniques. 