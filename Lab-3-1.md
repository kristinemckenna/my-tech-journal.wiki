### ARP Observation

In this lab, we pinged systems and analyzed Wireshark captures of the pings to better understand the flow of ARP traffic within a network.    

**Commands used:**

"arp -d" - to clear ARP cache            
"netsh interface ip delete arpcache" - to delete ARP cache if "arp -d" does not work                 
"ping X.X.X.X" - to ping the default gateway, the IP address of someone else on the same LAN, and the Google's Public DNS server         
"arp" - type into the filter bar at the top of Wireshark to create a display filter for ARP traffic only

**Pinging the Google DNS server:**                 
  
The target MAC Address for the Google DNS server does not actually show up in the request or reply in the capture. The server does not have a MAC Address to begin with because it is not a physical device, but rather a collection of servers. The DNS server uses only the IP address 8.8.8.8 to communicate and identify itself.

**Problems I encountered:**             

After using the command "arp -d", the terminal told me that the requested operation required admin privileges. To solve this, all I had to do was close the command prompt and start it again, however, this time running it as an administrator. If this happens in Linux, use the command "su -", which will prompt you to enter your username and password. Then, you will have root privileges, which is the Linux version of running the terminal as an admin. (Note that the username and password that you input in Linux will not show up as you type it in, however, it _is_ there.)  

Additionally, I had to do the first part of this lab (pinging my default gateway), multiple times before I got the correct output in the Wireshark capture. It showed different ARP broadcasts every time and I could not find what I was looking for when I analyzed them. To fix this issue, I had to: close Wireshark, delete the ARP cache from my computer multiple times (about 3-4), restart Wireshark, clear the ARP cache 3-4 times, start a capture in Wireshark, clear the ARP cache 3-4 more times, and then ping my default gateway. I got the right result after this, so I repeated this process for pinging both a student system and the Google DNS server.

                





