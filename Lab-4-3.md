# Simple 2 - Network Packet Tracer Lab

### Summary

In this lab, we built a network consisting of a laptop, router, server, and switches and configured them to connect them all. In simulation mode, we then pinged from the laptop to the server and sent HTTP packets via the laptop web browser to the server, and used an HTTP filter to analyze the traffic. Lastly, we saved the router configuration. 

### Commands used:                   
      
"ping X.X.X.X" - to ping from laptop to server  
"no shutdown" - to activate router                                  

### Important steps:

"http://X.X.X.X" to send HTTP packets from laptop to server                            

To save router configuration:                        
Router --> "Config" tab --> Save NVRAM
Power off router from "Physical" tab
Click the power button again to turn it back on
Use fast-forward button to get links back 
Check router to make sure the Interface IP addresses are still there      

Use simulation mode to analyze packet traffic between devices                                            

### Problems I faced: 

When trying to connect the switches the router using the ethernet straight-through cables, the links were red instead of green. To get them to connect, I had to activate the router from the router's CLI. First, I clicked on the interface that I wanted in the "Config" tab and made sure that the CLI was in "Router (config)#" mode. Then, I used the command "no shutdown". I repeated this for both FastEthernet0/0 and FastEthernet0/1. After doing this for both interfaces, the links finally turned green.