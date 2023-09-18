# Summary

In this lab we used Wireshark to analyze ICMP traffic to and from both Google's DNS Server and a partner's VM. I used my Kali VM and Win10 VM instead of a partner's.

# Commands

**ping X.X.X.X:** tests connectivity to a host by sending ICMP requests and waiting for a response, used to send packets to hosts both inside and outside of the LAN

# Important Steps/Reminders

### What is ARP?

"ARP stands for Address Resolution Protocol. It's a protocol used by network devices to map a network address (IP address) to a physical address (MAC address) on a local network. When a device wants to send data to another device on the same local network, it first checks if it has the physical (MAC) address of the destination device. If it doesn't have the address, it sends an ARP request message to the network asking for the address of the device with the specific network (IP) address it wants to communicate with. The ARP request message is broadcast to all devices on the network, and the device with the requested IP address responds with its MAC address. Once the requesting device receives the MAC address of the destination device, it can use it to send packets of data directly to that device." (Taken from my 2022-23 NET-150 tech-journal because I like the definition I used.)

### How do you capture and analyze traffic using Wireshark?

- open Wireshark 
- click on desired network
- click capture icon 
- end capture 
- filter traffic results using filters for what you're looking for - "arp", "icmp", etc.
