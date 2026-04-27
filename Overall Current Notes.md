# Overall Current Notes:



## Switch and Router Basic Config:



Commands to Remember:

\-show cdp ne detail

\-wr mem

\-show ip(v6) route

\-show ip(v6) int

\-show ip(v6) int br

\-do show run | (beg line) (include) (section)

\-ssh "username"@"ip address" (used to ssh from command prompt or terminal)

\-do (add before a command to allow it to run in config t mode when its an enable mode command)



Show commands:

\-show run

\-show ip route

\-show ip int br

\-show interfaces

\-show interfaces trunk











Adding hostname and passwords:

enter global config mode (line con 0

config t)

\-hostname "device name"

\-enable secret "password"

\-line console 0

\-password "password"

\-login

\-line vty 0 4

\-password "password"

\-login

\-transport input ssh telnet (router only)

\-exit

\-service password-encryption



To add login message:

\-banner motd "%message%" (the percentage symbol can be any character as long as its not included in message)



Router and Switch Interface Config:

enter global config mode (config t)

\-interface "interface name and number"

\-ip address "ipv4 address" "subnet"

\-ipv6 address "ipv6 address"/64  (global address)

\-ipv6 address "ipv6 address" link-local   (LAN address)

\-description "description" (optional)

\-no shutdown

enter back into global config mode (exit)

\-ipv6 unicast-routing (router only)

\-no ip domain-lookup





Switch default gateway:

enter global config mode (config t)

\-ip default-gateway "ipv4 address"

\*-\*exit



Follow these steps to assign the dual-ipv4-and-ipv6 template as the default SDM template:

\-S1# configure terminal

\-S1(config)# sdm prefer dual-ipv4-and-ipv6 default

\-S1(config)# end

\-S1# reload (save your config)



Configure ssh on router

enter global config mode (config t)

\-hostname "device name"

\-ip domain name "chosen name for domain"

\-crypto key generate rsa

How many bits in the modulus \[512]: 1024

\-username "username" secret "password"

\-interface "interface name and number"

\-ip address "ipv4 address" "subnet"

\-no shutdown

\-line vty 0 4

\-login local

\-transport input telnet ssh

\-exit

\-enable sec "password"



## Vlan Config:





Often the interface id in class is g\*/\*/\* no f1/\*/\* (Can use "do show ip int br" to look over the interfaces)



From network device (routers, switches, etc.) to network device it'll always be switchport mode trunk while from network device to end device (computers and such) it'll always be switchport mode access



del vlan.dat (used to delete vlan data)





How to name a vlan:

\-configure terminal

\-vlan <vlan-id>

\-name <vlan-name>

\-end



How to sign it to the correct interfaces:

\-config t

\-interface "interface-id"

\-switchport mode access

\-switchport access vlan "vlan-id"

\-end



How to configure vlan trunks:

\-config t

\-interface "interface-id"

\-switchport mode trunk

\-switchport trunk native vlan "vlan-id"

\-switchport trunk allowed vlan "vlan-list" (use commas to separate the list)

\-end



how to configure a range of interfaces at once:

interface r "g1/0/2-17"  (<--- example)



How to configure vlan on router (for multiple ports in router):



Switch Side:



configure terminal



interface <interface-id>

switchport mode access

switchport access vlan <vlan-id>



end



Router Side:



configure terminal



interface g0/0

ip address <ip-address> <subnet-mask>

no shutdown



interface g0/1

ip address <ip-address> <subnet-mask>

no shutdown



end



(make sure the interfaces, ip's, and vlans all match)



Configure Router Sub interfaces(for singular port in router):



configure terminal



interface g0/0/1.10

encapsulation dot1Q 10

ip address <ip-address> <subnet-mask>



interface g0/0/1.20

encapsulation dot1Q 20

ip address <ip-address> <subnet-mask>



! Repeat for additional VLANs



interface g0/0/1

no shutdown





LACP configuration:

\-int range "range of interfaces"

\-channel-group "group #" mode active (for PAgP it would be mode desirable)

\-exit

\-interface port-channel "#"

\-switchport mode trunk





## DHCP:



DHCP

\-ip dhcp excluded-address "low address high address"

\-ip dhcp pool "name"

\-network "network ip address+subnet" (if the vlan 10 address is 172.16.10.\* then the network ip would be 172.16.10.0)

\-default-router "router ip address"

\-dns-server "dns ip" (usually 1.1.1.1 or 8.8.8.8)

\-domain-name "name of domain"

\-lease "days" "hours" "minutes"

repeat for all networks











\-interface "interface"

\-ip helper-address "ip address"





### IPv6:

A flag- autoconfiguration

O flag- other (additional information)

M flag- managed





\-ipv6 unicast-routing must be added







##### enabling slaac:

make sure the router has an interface with an ipv6 address

\-config t

\-ipv6 unicast-routing

(flags   a=1  o=0  m=0)



##### enabling stateless with dhcp server:

\-interface "interface"

\-ivp6 nd other-config-flag

\-exit



repeat for all interfaces that need ipv6 enabled

(flags   a=1  o=1  m=0)





##### enable stateful dhcp on an interface:

\-interface "interface"

\-ipv6 nd managed-config-flag

\-exit







##### configuring a stateless dhcpv6 server:

\-ipv6 unicast-routing

\-ipv6 dhcp pool "name"

\-dns-server "dns ip"

\-domain-name "name of domain"



\-interface "interface"

\-ipv6 address "link local ip address" link-local

\-ipv6 address "ipv6 address"/64

\-ipv6 nd other-config-flag

\-ipv6 dhcp server "dhcp pool name"



##### configuring a stateful dhcpv6 server:

\-ipv6 unicast-routing

\-ipv6 dhcp pool "name"

\-address prefix "prefix ip" (ex: 2001:4e6:1060:c01d::/64)

\-dns-server "dns ip"



\-interface "interface"

\-ipv6 address "link local ip address" link-local

\-ipv6 address "ipv6 address"/64

\-ipv6 nd prefix default no-autoconfig

\-ipv6 nd managed-config-flag

\-ipv6 dhcp server "dhcp pool name"



tip:

any network names user generated should be in all caps

