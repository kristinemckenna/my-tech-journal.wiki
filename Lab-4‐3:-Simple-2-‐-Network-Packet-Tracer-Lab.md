# Summary

- Built a Packet Tracer network consisting of a Laptop, Switch, Router, Switch, and Server
- Configured them accordingly in order to successfully communicate between devices
- Tested connectivity by sending packets
- In Simulation mode, sent HTTP packets across the network and analyzed the HTTP traffic using a filter

# Commands

**ping X.X.X.X :** sends packets to test connectivity between devices

_In Router CLI (Admin Mode):_

**no shutdown :** enables interface to allow connections and pass traffic

# Important Steps/Reminders

**Save Router Configuration:**

- Click on Router
- Click Config tab
- Save NVRAM
- Power Router off from Physical tab
- Power Router back on
- Interface configuration(s) should still be there

**Connecting Switch to Router:**     
                                                                   
In order to successfully connect the Switch to the Router you have to use the command 'no shutdown' from admin mode in the Router CLI                           

- Click interface of desired Switch from Config tab
- Return to Router CLI and use 'no shutdown' command
- Click on Config tab and choose the other interface
- Return to Router CLI and use 'no shutdown' command
- Connection should now turn green