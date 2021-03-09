## Configuring PAT

Define "Inside" and "Outside" interfaces

Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120)

(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

keeping the pool small so it only has 1 address on purpose 

Create an access-list

(config)#access-list 1 permit 192.168.0.0 0.0.0.255

Assign pool and access rule to interface with nat statement

(config)#ip nat inside source list 1 pool test overload (overload is done to max the amount of possible ips)

you can run this to ensure that it is working you should see addresses populate

#show ip nat translations

## Using simulation and protocol filters

in the bottom right of packet tracer you can switch it to simulation mode and from there you can select filters to seet packets. This can be helpful to see how things are traveling and where issues may be. 