# Routing Lab

### Summary

In this lab, we built and configured a network made up of 3 sub-networks and pinged across them. Then, we used a sniffer to analyze the packet traffic back and forth.

### Commands used:

"no shutdown" - used in router CLI to turn port status to up (basically turns it on)

"ping X.X.X.X" to ping other PCs           

### Important steps:

make sure IPs of workstations are in the same network as the default gateway - I used 192.17.3.X, 192.17.4.X, and 192.17.5.X          

turn off the router and switch to install FastEthernet ports or Gigabit ports, just stay consistent throughout the network with the one you used  

keep track of which port is for incoming packets on the sniffer

### Questions to consider:

How did you connect to a router?                   

To connect a router to a switch/hub connect them using a copper straight-through wire. Then, use the command "no shutdown" in the router CLI for the port that it is connected to. 

To connect the PCs to the router, use the copper cross-over wire and the same "no shutdown" command in the CLI for the port that it's connected to

### Problems I had:

I couldn't get the router to connect to the PCs for a while. All I had to do was change the type of wire I was using from the copper straight-through to the copper cross-over.