### Simple Routing Lab

In this lab, we configured the IP addresses, subnet masks, and default gateway addresses of devices in a simulated environment to successfully ping amongst PCs (connected with a multilayer switch) across different networks and observed the traffic of the pings.

### **Commands used:**          
"ping X.X.X.X" - to ping between PCs

### **Questions to consider:**

**How do you set the gateway address on a workstation in Packet Tracer?**     
   
To set the gateway for a workstation in Packet Tracer, click on the PC, click on the "Config" tab, then click "Settings", and enter the gateway IP in the "Gateway" field. Make sure that the "Static" button above the "Gateway" field is selected.              

**How do you set the IP and subnet mask on different interfaces of a multilayer switch?**                       
                           
To set the IP address on different interfaces of a multilayer switch, click on the multilayer switch, click on the "Config" tab, then pick the FastEthernet interface that you want to configure. Input the IP address into the IP address field. In this lab we set IPs for FastEthernet 0/1-0/3. To set the subnet mask, use the subnet mask field under the IP address field. In this lab we set the same subnet mask for all three PCs, 255.255.255.0.      

**How do you enter simulation mode in Packet Tracer?**                                  

To enter simulation mode in Packet Tracer, simply press the simulation button in the bottom right-hand corner. This will change the mode from real-time to simulation.                  

**How do you set which types of packets you want to see in Simulation Mode?**         

Packet Tracer will simulate many protocols by default, so to set which types of packets you want to see in simulation mode, you must first click the " Show All/None" button at the bottom of the window. Then, click "Edit Filters" and check the box of the protocol you want to filter in the IPv4 tab of the window. In this lab, we filtered the packets using ICMP.