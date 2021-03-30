- Setting up BGP for the router

router bgp AS_Number_for_Router ( This can be changed later in bgp just use ? to see the command list)

- Once you are in BGP you need to set neighbors and then the networks on on that AS

(config-router) neighbor ip_of_peer remote-as as-number_of_peer

- Setting the networks for the AS, Remember a network can only belong to one AS

 (config-router) network 10.10.52.0 mask 255.255.255.0
