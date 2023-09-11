# Summary

- Observed the traffic of packets sent to hosts both inside and outside of the LAN using filtered Wireshark captures of the Ethernet Interface
 
# Commands

- ipconfig /all: used to find MAC Address and IP Address of Default Gateway 
- ping X.X.X.X: tests connectivity to a host by sending ICMP requests and waiting for a response, used to send packets to hosts both inside and outside of the LAN

# Important Steps/Reminders

### **What is a MAC address and what are its components?**

- Media Access Control (MAC) Address

- MAC Address is the unique physical address of a device, assigned by manufacturer to a Network Interface Controller (NIC)

- First half is known as the Organizationally Unique Identifier (OUI), identifies the manufacturer or vendor of the device

- Second half is known as the Network Interface Controller (NIC), identifies the specific device

### **How to get a MAC address?**

- Use the command ipconfig /all

### **What is Wireshark and how do you use it?**

- Wireshark is a program used to analyze traffic over networks

- In Wireshark, choose network you want to analyze, in the case of this lab we chose Ethernet

- Click capture icon

- When ping is finished stop capture

### **How to find a protocol in Wireshark?**

- When analyzing a capture of network traffic in Wireshark, you can filter the capture for specific protocol

- Use filter bar found above capture results
- Filter for specific protocol, we used "icmp" to filter for Internet Control Message Protocol (ICMP)

- Filtering makes it much easier to navigate the capture, especially for ICMP since the results become organized as requests and responses