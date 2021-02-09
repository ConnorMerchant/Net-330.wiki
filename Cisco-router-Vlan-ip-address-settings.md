- Sets routing and Ip addresses for Vlans done on a router or switch but only if its acting as the gateway or dns for the Vlan

(config)ip routing (turns on routing on multilayer switches)

(config)interface vlan x (x is the vlan number)

(config-if)ip address x.x.x.x 255.255.255.0 (set the ip address for vlan x on a routing switch, set the subnetmask to match the vlans)
