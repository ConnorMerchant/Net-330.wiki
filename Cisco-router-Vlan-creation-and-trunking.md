- Commands to create enable and adjust vlans and trunking, Most commands will start in config mode

x-y are variables

- Setting Vlans on multiple ports at once

(config)interface range FastEthernet 0/x-y (x-y = the ports that will be adjusted)

(config-if-range)switchport access vlan x  (x= the vlan number)

- Enable trunking

done in the config of an interface

(config-if)#switchport mode trunk  (trunk is a variable and can be switched to access by changing it)

- Adding and removing vlans from trunk

(config-if)#switchport trunk allowed vlan add x  (add can be replace by remove, x = the vlan number you want)




