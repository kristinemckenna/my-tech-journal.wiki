# Summary
In this lab, we used a starter Packet Tracer file and configured RIPv2 routing between the networks in order to allow communication between networks. 

# Commands Used + Important Steps/Reminders

### **Configuring RIP:**

enable config mode in Router CLI: 

enable
conf t

activate RIP routing and specify version:

version 2

specify networks directly connected to router:

network X.X.X.X
(repeat command for all applicable networks)

double check the networks in the routing table:

show ip route
(all configured networks should show up)

_repeat process for all routers_

### **Inspecting RIP Activity:**

enter simulation mode
event List Filters - Visible Event - Click Show All/None
edit Filters - Select RIP
click "Capture/Forward" button in the lower center of the screen repeatedly
choose packet to inspect
inbound PDU details
scroll to RIPv2 section
inspect info

