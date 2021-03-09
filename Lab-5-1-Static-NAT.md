
## Setting NAT interfaces

example on both inside and outside 

(config)#interface fastEthernet 0/0

(config-if)#ip nat inside

(config-if)#exit

(config)#interface serial 0/0/0

(config-if)#ip nat outside

(config-if)#exit

## commands for static NAT

50 being the address you want 10 being the actual address

(config)#ip nat inside source static 10.0.0.2 50.0.0.1