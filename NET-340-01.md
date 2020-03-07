## Week 8 - Setting Simple VOIP Network
* Router Network Configuration
* * enable -> configure t
* * interface fastethernet0/0
* * ip address 192.168.1.1 255.255.255.0
* * no shutdown
* Router DHCP Configuration
* * ip dhcp pool VOICE (give the name to the dhcp pool, for phone only)
* * network 192.168.1.0 255.255.255.0 (network that covered by the dhcp)
* * default-router 192.168.1.1 (default router for this ip distribution)
* * option 150 ip 192.168.1.1 (ip of the tftp server as set by dhcp option 150)
* Router Call Manager Express Configuration
* * telephony-service (enter to the telephony services)
* * max-dn 5 (max number of phone lines)
* * max-ephones 5 (max number of telephones)
* * ip source-address 192.168.1.1 port 2000 (ip of router where telephone will be registered and is running dhcp and tftp services, default port is 2000 for SCCP phones)
* * auto assign 1 to 5 (auto register the phones)
* Assign extensions to the lines
* * ephone-dn 1
* * number 10
* Switch VOIP VLAN Configuration
* * int range fastethernet 0/2-6
* * switchport mode access
* * switchport access voice vlan 1
* Switch VLAN 10 Configuration
* * vlan 10
* * name DATA
* * interface range fastethernet 0/2-6
* * switchport mode access
* * switchport access vlan 10
* Router VLAN 10 Gateway Configuration
* * interface fastethernet 0/0.10
* * encapsulation dot1q 10
* * ip address 192.168.10.1 255.255.255.0
* Switch DHCP Pool for Network
* * ip dhco pool DATA
* * network 192.168.10.1 255.255.255.0
* * default-router 192.168.10.1

## Week 8 - Dial-Peer and Multi-Site VOIP
### Branch Router
* Create sub-interface
* * int fa0/0.5
* * encapsulation dot1q 5
* * ip address 192.168.5.1 255.255.255.0
* * int fa0/0.20
* * encapsulation dot1Q 20
* * ip address 192.168.20.1 255.255.255.0
* Create DHCP Pool 
* * ip dhcp pool VOICE
* * network 192.168.5.0 255.255.255.0
* * default-router 192.168.5.1
* * option 150 ip 192.168.5.1
* * exit
* * ip dhcp pool DATA
* * network 192.168.20.0 255.255.255.0
* * default-router 192.168.20.1
* * option 150 ip 192.168.5.1
* * exit
* * ip dhcp excluded-address 192.168.5.1 192.168.5.10
* * ip dhcp excluded-address 192.168.20.1 192.168.20.10
* Set Up Telephony Services
* * telephony-service
* * max-ephone 10
* * max-dn 10
* * ip source-address 192.168.5.1 port 2000
* * auto assign 1 to 10
* * exit
* Set extensions
* * ephone-dn 1
* * number 2010
### Branch Switch
* Configure VLAN 5 and 20
* * vlan 5
* * name VOICE
* * vlan 20
* * name DATA
* * interface range fastethernet 0/2-6
* * switchport mode access
* * switchport access vlan 20
* * switchport voice vlan 5
* * spanning-tree portfast
### Connect two Router networks
* On Branch Router
* * ip route 192.168.50.0 255.255.255.0 192.168.100.1
* * ip route 192.168.10.0 255.255.255.0 192.168.100.1
* On HQ Router
* * ip route 192.168.20.0 255.255.255.0 192.168.100.2
* * ip route 192.168.5.0 255.255.255.0 192.168.100.2
### Router Dial-Peer Configuration
* On HQ Router
* * dial-peer voice 1 voip
* * destination-pattern 2...
* * session target ipv4:192.168.100.2
* On Branch Router
* * dial-peer voice 1 voip
* * destination-pattern 1...
* * session target ipv4:192.168.100.1

