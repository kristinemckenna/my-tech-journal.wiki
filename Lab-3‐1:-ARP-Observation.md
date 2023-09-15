# Summary

In this lab, we used Wireshark to capture and analyze ARP traffic to our Default Gateway, Google DNS Server, and a peer's system.

# Commands

**ping -c # X.X.X.X:**  tests connectivity to a host by sending ICMP requests and waiting for a response, used to send packets to hosts both inside and outside of the LAN, linux version of "ping X.X.X.X"

**sudo arp -d:** clears ARP cache

**sudo ip -s -s neigh flush all:** command used to clear ARP cache when "sudo arp -d" doesn't work

# Important Steps/Reminders

### **How to dump arp cache in Kali Linux:**

- open command terminal
- use command "sudo arp -d" or "sudo ip -s -s neigh flush all" to clear ARP cache
- enter password when prompted by sudo command
- I usually repeat the command a few times for peace of mind

### **Google DNS Server Question:**

"This is important.  What do you see in the ARP request and reply? Can you discern the MAC address for the google DNS server or not?  Can you explain what happened?"

The ARP request and reply give me no information about the google DNS server, only about the Default Gateway. The target MAC Address for the Google DNS server does not show up in the request or reply. The server does not have a MAC Address because it is not a physical device, but rather a collection of servers. The DNS server uses the IP address 8.8.8.8 to communicate and identify itself.

### **When Pinging on Linux:**

The # in "ping -c # X.X.X.X" is the number of packets you want to send to the system you're pinging. If you just use "ping X.X.X.X", Linux will repeat the command over and over and over again. I usually use "ping -c 4 X.X.X.X", which pings the host 4 times. I like to ping 4 times to replicated the results of the ping command on Win10.

