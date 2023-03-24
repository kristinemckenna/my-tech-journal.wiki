# Classful Subnetting

# Summary:

In this lab, we build a network with no starter file. We added modules to routers and configured the routers and the devices within the subnets in order to be able to communicate amongst the subnets. 

# Commands used:

"ping X.X.X.X" - to test connectivity between the subnets
"no shutdown" - to activate the ports within the routers to connect them to the subnets

# Important Steps:

Shut off routers to add serial ports. Turn the routers back on and connect them using the red Serial DCE cable. This is for router-router connections. Be sure to use the command "no shutdown" for ALL ports including the serial connections. Serial connections have their own subnet and IP addresses.                                                      

For router-switch connections, use the copper straight-through cable and connect them using Gigabit ports.                           

Configure the RIP in the routers in order to assure that the subnets can communicate with each other. This can be done in either the RIP section in the Config tab, or using CLI commands. In this lab, we used 192.168.1.0 as the over-arching network.                                                                                  