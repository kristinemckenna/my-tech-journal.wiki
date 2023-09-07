# Summary
- Ran commands in a command prompt to access information about the Ethernet Adapter of our Windows 10 VM
- Tested connectivity to both an inside source (Default Gateway) and outside source (www.google.com)
- Ran commands in order to measure transit delays of packets and search the Domain Name System (DNS) for specific DNS records
# Commands
**ipconfig:** displays TCP/IP network configuration values - gives IP address, Subnet Mask, Default Gateway, and Connection-Specific DNS Suffix for your Ethernet Adapter                                                                                                                                                                                                                                    
**ipconfig /all:** displays same information as 'ipconfig' with the addition of MAC/Physical Address and DNS server IP addresses                                         
**ping X.X.X.X:** tests connectivity to a host by sending ICMP requests and waiting for a response                                                                                                                                           
**tracert:** measures transit delays of packets and displays the route/path they take, really helpful if there's any issues with getting the packets to their destination or vice versa - gives names of routers, number of hops, and time it takes to get from each hop                                                                                                                                                                      
**nslookup:** searches DNS to provide domain name, IP address mapping, or any other specific DNS records                                                                                          
# Important Steps/Reminders                                                                                        
Make sure that your VM's network connection is changed from NAT to Bridged and that the Firewall is off for both Public and Private network settings (turn Firewall back on after lab is complete!)