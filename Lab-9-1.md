# Packet Tracer: Static Routing
# Summary:   
In this lab, we configured static routes in a network that contained a handful of subnets. We configured the static routes for 3 different routers. After inputting the subnets, we were then able to successfully test connectivity across the networks.
# Commands used:  
"ping X.X.X.X" - to test connectivity across networks                                
"R1(config)#ip route [IP of Network you want to reach] [Subnet Mask] [Next Hop - next router after gateway]" - to configure static routes via the command line (CLI)                            
# Important steps:

Entering static routes:                                    
On the router, go to "Config" tab                                                                                                  
Then select "Static" form the side menu and enter                                                                      
In the window enter the following:                                                                                  
Network - the network (place) you are trying to reach                             
Mask - your subnet mask                           
Next Hop - next router you reach after your default gateway                                 
Hit Add                                            

**Do this for all networks that are not directly connected to the router you are configuring**

# Questions to consider: 

Imagine a larger internet network with 25 different network segments (subnets). What would the challenge be with using "static routes"?                                

The challenge with using static routes in a larger internet network would be how time consuming and complex it would become to configure. In addition, if one link fails, static routes do not have the ability to re-route traffic. This means that someone would have to do so manually. To help configure and maintain static routes, network administrators can utilize dynamic routing protocols.
