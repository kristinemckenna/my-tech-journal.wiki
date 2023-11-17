# Summary
Created VLANs and configured interfaces on devices in order to enable communication between devices on the _same_ VLAN.
# Creating VLANs on a Switch:
- Click desired switch
- Config/VLAN Database
- Add the VLANs the switch will support (i.e. VLAN 10: ENG, VLAN 20: MKT, VLAN 30: ACT)
# Configuring an Interface as an Access Port:
- Configure which ports are in which VLAN
- Change the VLAN number for the Access Port configuration per interface (i.e. FastEthernet 0/1 can be VLAN 10 (ENG)
FastEthernet 0/2 can be VLAN 20 (MKT)
FastEthernet 0/3 can be VLAN 30 (ACT))

# Configuring an Interface as a Trunk Port:
- On desired interface change to Trunk and add VLANs (can leave default VLANs checked)
- If trunk port is going to connect 2 switches, create trunk ports for both interfaces