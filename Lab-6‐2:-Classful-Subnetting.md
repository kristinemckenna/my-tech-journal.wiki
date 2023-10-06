# Summary
- build a network with no starter file
- added modules to routers and configured the routers and the devices within the subnets in order to be able to communicate amongst the subnets.
# Commands Used
**ping X.X.X.X :** to test connectivity between devices/subnets                                                        
                                                              
_In Router CLI:_                                                                                          
"no shutdown" - change port state from down to up

# Important Steps/Reminders

- Shut off routers to add serial ports
- Turn the routers back on and connect them using the red Serial DCE cable - this cable is for router-router connections
- Be sure to use the command "no shutdown" for ALL ports including the serial connections
- Serial connections have their own subnet and IP addresses
- For router-switch connections, use the copper straight-through cable and connect them using Gigabit ports.
- Configure the RIP in the routers in order to assure that the subnets can communicate with each other - this can be done in either the RIP section in the Config tab, or using CLI commands. In this lab, we used 192.168.1.0 as the over-arching network.                                                            

### **Subnetting Steps:**

1. What's the class of the IP address (A, B, or C) based on the first octet:                                                  
Class A: 1.0.0.0 to 126.0.0.0                                                                                                     
Class B: 128.0.0.0 to 191.0.0.0                                                                                               
Class C: 192.0.0.0 to 223.0.0.0                                                                                                                                                                                     

2. What's the default subnet mask:

Class A: 255.0.0.0 (or /8 in CIDR notation)                                                                                                    
Class B: 255.255.0.0 (or /16 in CIDR notation)                                                                                           
Class C: 255.255.255.0 (or /24 in CIDR notation)                                                                                           

3. Choose a subnet mask that aligns with the number of usable hosts you want:

4. Identify the network and host portions

5. Calculate the number of subnets and hosts:

6. Use the subnet mask to calculate the number of subnets and the number of hosts per subnet. The formula is 2^n, where n is the number of host bits.

7. Assign IP addresses to each subnet, ensuring that they fall within the appropriate network range and DO NOT OVERLAP with other subnets.
