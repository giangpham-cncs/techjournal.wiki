## Lab 2.1 - Network Design
* VLANs configuration
  * On the config mode (config t)
  * switch1(config)#vlan vlan-id (from 2-4096)
  * switch1(config-vlan)#name name-of-vlan
  * switch1(config-vlan)#exit
* Configuring interface range and access ports
  * switch1(config)#interface range fastethernet 0/1-2
  * switch1(config-if-range)#switchport mode access
  * switch1(config-if-range)#switchport access vlan vlan-id (from 2-4096)
* Trunk ports configuration
  * switch1(config)#interface range gigabitethernet 0/1
  * then, type "switchport mode trunk"
  * type "switchport trunk allowed vlan all"
* Enable switch as a router
  * (config)ip routing
  * (config)interface vlan vlan-id
  * (config)ip address x.x.x.x 255.255.x.x
  * (config)exit

## Lab 3.3 - DHCP Server in Packet Tracer
* Create a pool for VLAN
  * Give a pool name
  * Router IP address as a Default Gateway
  * Leave DNS at 0.0.0.0
  * Set Start IP address for the last octet
  * Correct subnet mask
  * Set max users
  * Leave TFTP at 0.0.0.0
* DHCP Relay
  * Router forward VLANs to DHCP server
  * On Core Switch/Router
   * config t
   * interface vlan vlan-id
   * ip helper-address x.x.x.x (ip address of dhcp server)
  
## Lab 4.1 - Small Enterprise
* Enable routing on the router
  * (config)ip routing
  * (config)interface vlan vlan-number
  * (config)ip address 10.50.x.x 255.255.x.x
  * (config) no shut
* Add VLANs to the router/switch
  * (config)vlan vlan-number
  * (config)name name-vlan
  * (config)exit
* Configure interface range and ports
  * (config)#interface range fastethernet 0/1-2
  * (config-if-range)#switchport mode access
  * (config-if-range)#switchport access vlan vlan-id (from 2-4096)
* DHCP Pools
  * On Services -> DHCP -> Turn ON
  * serverPool is default - change last octet of Start IP address to 100 (eg: 10.50.50.0 -> 10.50.50.100)
  * Give a pool name
  * Default Gateway is Router address
  * DNS Server should be 0.0.0.0
  * Start IP address x.x.x.x and subnet mask 255.255.x.x
  * Maximum Users are closest to the available host
  * TFTP Server should be 0.0.0.0
* DHCP Replay (Router forward VLANs to DHCP Server)
  * On the Router -> CLI
  * enable -> config t
  * interface vlan vlan-id
  * ip helper-address x.x.x.x (IP address of DHCP server)
* DNS Configuration
  * Services -> DNS  -> Turn ON
  * Create A record for DNS server and DHCP server
  * Give a name, type A record, and IP address of DHCP and DNS

## Lab 5.1 - NAT Configuration - Static NAT
* On the Router 1, configure the IP address for fa0/0 and s0/0/0
  * Router>enable
  * Router#configure terminal
  * Router(config)#hostname R1
  * R1(config)#interface fastethernet 0/0
  * R1(config-if)#ip address 10.0.0.1 255.0.0.0
  * R1(config-if)#no shutdown
  * R1(config-if)#exit
  * R1(config)#interface serial 0/0/0
  * R1(config-if)#ip address 20.0.0.2 255.0.0.0
  * R1(config-if)#no shutdown
  * R1(config-if)#exit
* On the Router 0
  * Router>enable
  * Router#configure terminal
  * Router(config)#hostname R0
  * R0(config)#interface fastethernet 0/0
  * R0(config-if)#ip address 30.0.0.1 255.0.0.0
  * R0(config-if)#no shutdown
  * R0(config-if)#exit
  * R0(config)#interface serial 0/0/0
  * R0(config-if)#ip address 20.0.0.1 255.0.0.0
  * R0(config-if)#clock rate 64000
  * R0(config-if)#bandwidth 64
  * R0(config-if)#no shutdown
  * R0(config-if)#exit
* Configure Routing on Router 1 and Router 0
  * R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1
  * R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2
* On Router 1, configure "inside" and "outside" NAT interfaces
  * R1(config)#interface fastEthernet 0/0
  * R1(config-if)#ip nat inside
  * R1(config-if)#exit
  * R1(config)#interface serial 0/0/0
  * R1(config-if)#ip nat outside
  * R1(config-if)#exit
* On Router 1, create a static rule
  * R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
* Reference: https://sites.google.com/site/myyclassnotes/networking/acnl-lab/nat-pat-configuration-in-cisco-packet-tracer

## Lab 5.2 - NAT Configuration - PAT
* Configure Router interface
  * On Router 1
    * (config)#interface fastethernet 0/0
    * (config-if)#ip address 192.168.0.1 255.255.255.0
    * (config-if)#no shutdown
    * (config-if)#exit
    * (config)#interface serial 0/0/0
    * (config-if)#ip address 30.0.0.1 255.0.0.0
  * On Router 2
    * (config)#interface fastethernet 0/0
    * (config-if)#ip address 20.0.0.1 255.0.0.0
    * (config-if)#no shutdown
    * (config-if)#exit
    * (config)#interface serial 0/0/0
    * (config-if)#ip address 30.0.0.2 255.0.0.0
* On Router 1, set the default router to Router 2
  * (config)#ip route 0.0.0.0 0.0.0.0 30.0.0.2
* On Router 1: 
  * Configure "inside" and "outside" interface
    * (config)#interface fastEthernet 0/0
    * (config-if)#ip nat inside
    * (config-if)#exit
    * (config)#interface serial 0/0/0
    * (config-if)#ip nat outside
    * (config-if)#exit
  * Create Address Pool named "test" for the public IP address that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120)
    * (config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
  * Create an access-list that defines which internal IP's can use the Public IP pool test
    * (config)# access-list 1 permit 192.168.0.0 0.0.0.255
  * Access-list 1 (192.168) can be translated to PAT IP from pool test when going from inside to outside
    * (config)#ip nat inside source list 1 pool test overload

### Lab 5.3 - Champlain NAT
* On Border Router
  * access-list 1 permit 192.168.3.3 0.0.0.255
  * access-list 1 permit 192.168.3.5 0.0.0.255
  * access-list 1 permit 192.168.1.3 0.0.0.255
  * access-list 1 permit 192.168.1.5 0.0.0.255
  * ip nat pool test 216.93.154.53 216.93.154.53 netmask 255.255.255.0
  * ip nat inside source list 1 pool test overload
  * interface fastethernet 0/0 --> ip nat inside
  * interface fastethernet 0/1 --> ip nat outside
  * ip route 200.0.0.0 255.255.255.0 219.93.144.2
* On BT Router
  * ip nat inside source static 153.104.18.3 200.0.0.3
  * interface fastethernet 0/0 --> ip nat outside
  * interface fastethernet 0/1 --> ip nat inside
  * ip route 216.93.154.0 255.255.255.0 219.93.144.1

### Lab 7.1 - OSPF
* East Router
  * Set IP/Mask - GigaitEthernet0/0 (to Data Center router): 10.50.1.21 255.255.255.252
  * Set IP/Mask - GigaitEthernet0/1 (to East PC): 10.50.20.0 255.255.255.0
  * #router ospf 1
  * #network 10.50.20.0 0.0.0.255 area 0
  * #network 10.50.1.20 0.0.0.3 area 0
* Border Router
  * Set IP/Mask - GigaitEthernet0/0 (to Data Center router): 10.50.1.1 255.255.255.248
  * #router ospf 1
  * #network 10.50.1.0 0.0.0.7 area 0
* West Router
  * Set IP/Mask - GigaitEthernet0/0 (to Data Center Router): 10.50.1.34 255.255.255.252
  * Set IP/Mask - GigaitEthernet0/1 (to West PC): 10.50.40.1 255.255.255.0
  * #router ospf 1
  * #network 10.50.40.0 0.0.0.255 area 0
  * #network 10.50.1.32 0.0.0.3 area 0
* Data Center Router
  * Set IP/Mask - GigaitEthernet0/0 (to East Router): 10.50.1.22 255.255.255.252
  * Set IP/Mask - GigaitEthernet0/1 (to West Router): 10.50.1.33 255.255.255.252
  * Set IP/Mask - GigaitEthernet0/2 (to Border Router): 10.50.1.2 255.255.255.248
  * #router ospf 1
  * #network 10.50.1.0 0.0.0.7 area 0
  * #network 10.50.1.20 0.0.0.3 area 0
  * #network 10.50.1.32 0.0.0.3 area 0
* East PC
  * Set IP: 10.50.20.5
  * Set Subnet: 255.255.255.0
  * Set Default gateway:10.50.20.1
* West PC
  * Set IP: 10.50.40.5
  * Set Subnet: 255.255.255.0
  * Set Default gateway:10.50.40.1

### Lab 8.1 - Build a Network Challenge 1
* Configure network on BTV-Router
  * Fa0/0 172.16.10.1 255.255.255.0
  * Se0/1/0 172.16.0.1 255.255.255.252
* Configure OSPF on BTV-Router
  * router ospf 1
  * network 172.16.0.0 0.0.0.3 area 0
  * network 172.16.10.0 0.0.0.255 area 0
* Configure network on MTL-Router:
  * Fa0/0: 172.16.20.1 255.255.255.0
  * Se0/1/0: 172.16.0.2 255.255.255.252
* Configure OSPF on MTL-Router
  * router ospf 1
  * network 172.16.20.0 0.0.0.255 area 0
  * network 172.16.0.0 0.0.0.3 area 0
* Configure VLAN on BTV-DMS
  * interface vlan 10
  * ip address 172.16.10.2 255.255.255.0
  * interface vlan 6 
  * ip address 172.16.6.1 255.255.255.0
  * interface vlan 5
  * ip address 172.16.5.1 255.255.255.0
  * interface fa0/1
  * vlan 10
  * interface fa0/2
  * vlan 5
  * interface fa0/6
  * vlan 6
* Configure OSPF on BTV-DMS
  * ip routing
  * router ospf 1
  * network 172.16.10.0 0.0.0.255 area 0
  * network 172.16.5.0 0.0.0.255 area 0
  * network 172.16.6.0 0.0.0.255 area 0

### Lab 8.2 - Build a Network Challenge 2 - BGP
* On BTV Router
  * default route 0.0.0.0 0.0.0.0 192.168.2.1
  * default-information originate
  * redistribute ospf 1
* OSPF Foster 202
* BGP Vermont ISP
  * router bgp 1010
  * neighbor 172.16.0.1 remote-as 3033
  * neighbor 192.168.3.2 remote-as 34908
  * neighbor 192.168.4.2 remote-as 5132
  * network 10.200.24.0 mask 255.255.255.0
* BGP Pacific ISP
  * router bgp 2054
  * neighbor 172.16.0.1 remote-as 3033
  * neighbor 192.168.3.2 remore-as 34908
  * neighbor 192.168.4.2 remote-as 5132
  * network 10.200.24.0 mask 255.255.255.0
* BGP Partner
  * router bgp 34908
  * neighbor 172.16.0.1 remote-as 3033
  * neighbor 192.168.4.2 remote-as 5132
  * network 10.200.24.0 mask 255.255.255.0
* BGP Customer
  * router bgp 5132
  * neighbor 192.168.3.2 remote-as 34908
  * neighbor 172.16.0.1 remote-as 3033
  * network 172.16.6.0 mask 255.255.255.0
* BGP Foster 202
  * router bgp 3033
  * neighbor 192.168.4.2 remote-as 5132
  * network 10.200.24.2 mask 255.255.255.0
  * neighbor 192.168.3.2 remore-as 34908
  * network 10.15.6.0 mask 255.255.255.0


### Lab 9.1 - IPSEC

### Lab 10.1 - Cisco Access Control List (ACL)
#### Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL
* Create standard ACL on R3
  * enable, using "Cisco" as a password
  * in config terminal mode
  * R3(config)#ip access-list standard STND-1
  * R3(config-std-nacl)#deny 192.168.11.0 0.0.0.255
  * R3(config-std-nacl)#permit any
* Apply the ACL
  * R3(config)#interface serial 0/0/0
  * R3(config-if)#ip access-group STND-1 in
  * R3(config-if)#end
#### Block network 192.168.10.0/24 from reaching the Internet
* Create extended ACL on R2
  * enable, using "Cisco" as a password
  * in config terminal mode
  * R2(config)#ip access-list extended EXTEND-1
  * R2(config-ext-nacl)#deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
  * R2(config-ext-nacl)#permit ip any any
* Apply the ACL
  * R2(config)#interface serial 0/0/0
  * R2(config-if)#ip access-group EXTEND-1 out
  * R2(config-if)#end
#### Configure the network to deny all access from the ISP to the File Server (192.168.20.210). Allow access from any other device.
* Create extended ACL on R1 
  * On R1, enable with "Cisco" password, turn on config terminal mode
  * R1(config)#ip access-list extended EXTEND-2
  * R1(config-ext-nacl)#deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
  * R1(config-ext-nacl)#permit ip any any
* Apply the ACL
  * R1(config)#interface serial 0/2/0
  * R1(config-if)#ip access-group EXTEND-1 out
  * R1(config-if)#end
#### Configure only Mail access to the Mail Server (192.168.20.200)
* On R1
  * enable with "Cisco" password, turn on config terminal mode
  * R1(config)#ip access-list extended EXTEND-2
  * R1(config-ext-nacl)#deny icmp 192.168.30.0 0.0.0.255 host 192.168.20.201 80
  * R1(config-ext-nacl)#deny icmp 192.168.10.0 0.0.0.255 host 192.168.20.201 80
  * R1(config-ext-nacl)#deny icmp 192.168.11.0 0.0.0.255 host 192.168.20.201 80
  * R1(config-ext-nacl)#permit ip any any
* Apply the ACL
  * R1(config)#interface serial 0/1/0
  * R1(config-if)#ip access-group EXTEND-2 out
  * R1(config-if)#exit
  * R1(config)#interface serial 0/0/0
  * R1(config-if)#ip access-group EXTEND-2 out
  * R1(config-if)#end
#### Configure only Web access to the Web Server (192.168.20.201)
* On R1
  * enable with "Cisco" password, turn on config terminal mode
  * R1(config)#ip access-list extended EXTEND-2
  * R1(config-ext-nacl)#deny tcp 192.168.30.0 0.0.0.255 host 192.168.20.201 eq 25
  * R1(config-ext-nacl)#deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.201 eq 25
  * R1(config-ext-nacl)#deny tcp 192.168.11.0 0.0.0.255 host 192.168.20.201 eq 25
  * R1(config-ext-nacl)#permit ip any any
* Apply the ACL
  * R1(config)#interface serial 0/1/0
  * R1(config-if)#ip access-group EXTEND-2 out
  * R1(config-if)#exit
  * R1(config)#interface serial 0/0/0
  * R1(config-if)#ip access-group EXTEND-2 out
  * R1(config-if)#end