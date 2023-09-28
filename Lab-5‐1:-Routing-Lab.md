# Summary

- Created a network in Packet Tracer composed of 3 sub-networks
- Tested connectivity across the networks
- Used a sniffer to inspect packets sent back and forth across the networks

# Commands
 
**ping X.X.X.X :** sends packets to test connectivity between devices

_In Router CLI (Admin Mode):_

**no shutdown :** enables interface to allow connections and pass traffic


# Important Steps/Reminders

- stay consistent with IP Addresses when making networks, pay attention to Subnet Mask
- make sure that IPs are in the same network as the Default Gateway (used 192.168.10.1, 192.168.20.1, and 192.168.30.1 in this lab)
- keep track of what port is incoming/outgoing packets for sniffer 

### How did you connect to a router?

- connect to a switch/hub/sniffer /w copper straight-through wire
- connect to a PC using copper cross-over wire
- hover over router, check if connected ports are up or down
- if down, use "no shutdown" command in router CLI to turn desired ports on