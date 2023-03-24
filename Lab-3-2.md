# Exploring Broadcast Domains

# Summary:

In this lab, we used Wireshark to capture and analyze the packets sent and received by pinging Google's DNS Server (8.8.8.8). We analyzed the ICMP responses to determine what the source and destination MAC addresses were

# Commands used:

"ping 8.8.8.8" - to test connectivity between our device and the Google DNS Server

# What is ARP?

ARP stands for Address Resolution Protocol. It's a protocol used by network devices to map a network address (IP address) to a physical address (MAC address) on a local network. When a device wants to send data to another device on the same local network, it first checks if it has the physical (MAC) address of the destination device. If it doesn't have the address, it sends an ARP request message to the network asking for the address of the device with the specific network (IP) address it wants to communicate with. The ARP request message is broadcast to all devices on the network, and the device with the requested IP address responds with its MAC address. Once the requesting device receives the MAC address of the destination device, it can use it to send packets of data directly to that device.

# How to Capture and Analyze Network Traffic in Wireshark: 

Click on the network that you want and then click capture                          

To analyze traffic, use filters such as "arp" and "icmp" 

