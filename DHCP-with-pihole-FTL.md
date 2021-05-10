# pihole-FTL dnsmasq
Pihole uses dnsmasq at the backend for their DNS server.  
They also uses the same dnsmasq to do DHCP server that can be activated from the admin screen.  
Activating the built-in DHCP server creates a file in /etc/dnsmasq.d/

# Class ID
DHCP allows something called class ID to segment a class.  
This means that we can specifically assign DHCP address to certain machines.
The config file below uses class ID to segment a network

`######################################################################`  
`# DHCP server only for selected class id for Windows defined by      #`  
`# ipconfig /setclassid <Network Interface> <user-class>              #`  
`#                                                                    #`  
`# This file sets up user-class                                       #`  
`# red: 172.30.100.128/26                                             #`  
`# blue: 172.30.100.192/26                                            #`  
`#                                                                    #`  
`######################################################################`  

`### If this is the only DHCP Server`  
`#dhcp-authoritative`  

`### Options for red`  
`dhcp-match=set:red,option:user-class,aknet`  
`dhcp-range=tag:red,172.30.100.129,172.30.100.190,24h`  
`dhcp-option=tag:red,option:dns-server,172.30.100.11`  

`### Options for blue`  
`dhcp-match=set:blue,option:user-class,aklab`  
`dhcp-range=tag:blue,172.30.100.193,172.30.100.254,24h`  

`### General Settings`  
`dhcp-option=option:router,172.30.100.1`  
`domain=aknet.local,172.30.100.0/24,local`  
`dhcp-ignore=tag:!red,tag:!blue`  

`#dhcp-userclass=red,aknet`  
`#quiet-dhcp`  
`#log-dhcp`  