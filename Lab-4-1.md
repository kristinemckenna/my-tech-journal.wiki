### Observing ARP in Packet Tracer                

In this lab, we used Packet Tracer to create a simulated network comprised of 4 PCs and 1 Switch. After pinging the computers to each other, we analyzed the address table of the switch and ARP tables of the PCs.                 

### **Commands used:**

In PC Command Prompt:          

"arp -a" - to see the ARP table entries of the PC   
"ping X.X.X.X" - to ping another computer, X.X.X.X being the IP Address of the device you want to ping   

In Switch CLI:
                               
"enable" - to enter admin mode                            
"exit" - to get back to the basic mode for admin         
"show mac-address-table" - to see the address table of the switch                          
                        

### **Important steps to note:** 

Use the Devices section in the lower left corner of Packet Tracer to find the devices you want to use to build a network 

Hold the mouse over a device to see its configuration

To configure a computer's IP address:                                                          
click on the computer, click on the Config tab, then FastEthernet0 (Fa0)
use IP addresses on the same network, ex: 10.10.10.X, in this lab we used X --> 100,101,102,103
use the same Subnet Mask for all of them, in this lab we used 255.255.255.0

To examine the address table of the switch:                                         
click on the switch and click CLI (Command Line Interface)                    
if the prompt looks like Switch>, type enable to enter admin mode                                   
if the prompt looks like Switch(config)#, type exit to get back to the basic mode for admin                             
when I did the lab, the prompt looked like Switch(config-if)#, so I had to use the command exit twice to return to the basic mode for admin                  
type show mac-address-table                                               

Use the lightning bolt icon to connect devices, in this lab we used the straight black cable (ethernet straight-through)

Use the command prompt to ping another PC using its IP Address

After assuring that all of the PCs can ping each other with ease, the MAC Address table of the switch (which was empty before) will now show the Vlans, MAC Addresses, Types, and Ports of the devices on the network.                                        

### Questions to consider:

What does it mean to for PCs to be "on the same network"?                                                

When PCs are “on the same network”, it means that they are connected to each other in a way that allows them to communicate and share resources. Typically, they are connected to each other through the use of a router and switches. Routers and switches manage communication inside a LAN and provide the PCs with access to the internet. When devices have the same six characters at the beginning of their IP addresses, it is an indicator that they are connected to the same network.
