### Observing LAN Activity

In this lab, I pinged the Default Gateway address of my PC, then pinged a website outside of my LAN and observed the results of the pings using Wireshark. This lab was pretty straightforward and I didn't run into any problems while completing it. 

### Commands Used (in order):

ipconfig /all to find the Default Gateway address      
ping [address] to ping both the Default Gateway and site address


### Questions to Consider:

**What is a MAC address and what are its components?**

The MAC Address is the physical address of the device you are using. All devices have their own unique MAC Addresses.

**How do you get a MAC address?**

You can find the MAC address of your device by using the command ipconfig /all. 

**What is Wireshark and how to use it?**

Wireshark is used to analyze packets sent over a network. Choose the network in which the packets you are looking to analyze with be sent, in this case, Ethernet. Next, click capture. The requests and responses to the ping will show up in the Wireshark Capture. When the ping is over, stop the capture to analyze the packets.  

**How to find a protocol in Wireshark?**

To find a protocol in Wireshark, use the filter bar above the captures. In this case, we used the search "icmp" to find the Internet Control Message Protocol (ICMP). 



