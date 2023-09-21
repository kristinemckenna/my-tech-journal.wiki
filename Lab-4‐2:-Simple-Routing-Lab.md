# Summary

**In Packet Tracer we:**
- Configured IP Addresses, Subnet Masks, and Default Gateways in PCs
- Configured IP Addresses, Subnet Masks, and Default Gateways in Multi-Layer Switch to be able to communicate between PCs 

# Commands

**ping X.X.X.X :** sends packets to test connectivity between devices

# Important Steps/Reminders

**How do you set the gateway address on a workstation in Packet Tracer?**                                                      

- Click desired PC
- Click Config tab
- Click Settings
- Enter Default Gateway IP Address in Gateway/DNS IPv4 box

**How do you set the IP and subnet mask on different interfaces of a multilayer switch?**                                                                    

- Click Multi-Layer Switch
- Click Config tab
- Choose desired FastEthernet interface
- Input IP Address into IP field
- Input Subnet Mask in Subnet Mask field under the IP field
- Repeat for all desired interfaces
                                                   
**How do you enter simulation mode in Packet Tracer?**                      

- Click Simulation icon in the bottom right hand corner
                                            
**How do you set which types of packets you want to see in Simulation Mode?**    

- Click Show All/None
- Click Edit Filters
- Check the box of protocol that you want to filter                                           

**What is the Subnet Mask?**                                                                   

A Subnet Mask acts as a filter for IP addresses in a network. It filters by separating the network and host portions of IP addresses, which makes it easy to tell who is and isn’t part of a network.. This helps organize traffic in and out of the network and makes sure that communications between devices get to where they need to go. 

**What is the Default Gateway?**                                                         

The Default Gateway is a bridge between networks. Communications from one network to another first go through the Default Gateway. This is because the Default Gateway, usually a router, is able to ensure that data transfer in and out of a local network is routed correctly by forwarding data to its appropriate destination. 

**Why does the Destination MAC of the packet arriving at the switch match the Source MAC of the packet leaving the switch?**                                                                            

The destination MAC of the packet arriving at the switch matches the source MAC of the packet leaving the switch because the information in the switch updates and changes the destination MAC address of the incoming packet to the MAC address of the outgoing packet. The ARP process sets the frame’s destination to the one found in the ARP  table from the incoming frame.