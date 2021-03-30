- Create OSPF instance
router ospf instance_number [1 is fine]

- Tell it to advertise on Area 0 all its (the router you are on) directly connected networks 

(config-router) network network_address wildcard_mask area 0


- Useful notes

Use "default-information originate" in OSPF config to send default route to other routers in the area
Use "redistribute ospf 1" in BGP config to advertise all of the Foster 202 Co routes
