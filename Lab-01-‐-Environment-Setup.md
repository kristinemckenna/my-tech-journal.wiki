# Summary:

In this lab, we configured our own firewall to separate our LAN from the SYS255-WAN and configured our Win10 workstation to communicate with the internet.

### Commands:

- ping champlain.edu (select 8 to get shell, execute ping, exit to leave shell)
- whoami 
- hostname
- ping -n 1 google.com
- ipconfig
- tracert -h 3 champlain.edu


# Steps/Reminders:

PfSense assumes that the first interface is connected to your LAN, so you have to manually check that the interfaces are assigned to the appropriate networks and IP addresses. You have to manually assign the networks and configure the IP addresses for each interface. 

- To check the interface addresses, find out the MAC addresses of each interface in the "Edit Settings" tab of the VM.

### STEP 1 - Assigning the Interfaces

- Select 1 to reassign interfaces
- Double check the the MAC addresses match the VM settings. 
- Do not configure VLANs
- WAN name changed to em0
- LAN name changed to em1
- If prompted for an optional interface just press <Enter> to bypass
- Proceed

### STEP 2 - Configuring the IP Addresses

- Select 2 to set IP Address
- Select 1 to pick WAN
- Do not use DHCP
- 24-bit subnet mask
- WAN's upstream gateway is 10.0.17.2
- Use same gateway for IPv4 name server
- No DHCP or IPv6
- <Enter> to bypass IPv6
- No to HTTP for GUI, we want secure https                                                                                                                            
- Select 2 to pick LAN
- No DHCP
- LAN IP is 10.0.5.2 (same for every student)
- 24-bit subnet mask
- No upstream gateway for LAN, you are the gateway for the LAN
- No DHCP
- <ENTER> to bypass IPv6
- No to enabling a LAN DHCP server
- No to reverting to HTTP

Configure Win10 client then complete the configuration of fw01 through the web interface.

### STEP 3 - wks01 Win10 Configuration

- Make sure that the VM network is on LAN

Hostname/computer name should be set to wks01-kristine.

- File Explorer
- Right-click "This PC"
- "Properties"
- "Change Settings"
- "Change" next to "To rename this computer..."
- wks01-kristine

Set up a new local administrative user account. (via wks01 New Local Account document)

- "Add a new local user (note, added -loc), and don’t forget those password reminders. Now let’s change the account type."
- "Add your user to the local administrator's group."
- "Logout and Login again"

Should now be in new local admin account and hostname.

- Configure IPv4 
- Navigate to "Internet Protocol Version 4 (TCP/IPv4) Properties"
- Use the following IP address
- IP address: 10.0.5.100
- Subnet Mask: 255.255.255.0
- Default Gateway: 10.0.5.2
- Use the following DNS server addresses:
- Preferred DNS server: 10.0.5.2
- OK

### STEP 4 - fw01 GUI Configuration

Must adjust the firewall (fw01) in order to connect wks01 to the internet.

- Navigate to fw01's LAN IP
- Bypass any certificate warning
- Use same user+pass to log in to PfSense console
- Skip over wizard and leave the setting checked to override DNS server on WAN

System Wizard: General Information

- Hostname: fw1-kristine
- Domain: kristine.local
- Primary DNS: 8.8.8.8

System Wizard: Configure WAN Interface

- RFC1918 Networks: Uncheck "Block private networks from entering via WAN"

System / User Manager: Set Root Password

- If you set it, make sure to remember it. Remember all passwords used/changed.








