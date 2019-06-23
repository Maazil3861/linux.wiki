# Basic Networking 
* IP ( internet protocol) address  
* Subnet Mask (netmask) address (more accurate information of IP).  
* Gateway address (communicate between two network ).  
* DNS server address ( Convert the name of website to IP address ).  
* Local network traffic stays within the subnet.  
* Any requests for network services (websites,email,downloading files) outside of the subnet have to go through the gateway.  
* DNS queried to find the IP address for a given domain name.  
* Once the destination is determined the data request has to leave the network via the gateway.    

More network setting  
   * local (loopback) IP address 127.0.0.1    
   * MAC (hardware) address by network interface adopter.  
Router  
   * Router direct network traffic to their destinations.Collection of routing information are stored in `routing tables`.  

# Networking in Linux   
* `ifconfig` and `ip addr show` : View your IP address configuration settings.  
* `ip router show` and `router` and `netstat -r` : view your default router (getway) setting.  
* `test network connectivity`: ping -c 3 linuxacademy.com  
* `/etc/hosts`:  local name resolution file for the local host and for small network.  
* `/etc/resolv.conf` : file that contains the IP adress(es) of DNS servers the system should contact.      
 
`view your IP address configuration same ` $ ip addr show   
Note : `link` `inet` is local address.   
Note : `ehtho` `inet`actual address of system and communicate to other system in the network.  
Note : `link/ether` MAC address of interface. 

`view your IP address configuration same ` $ ifconfig    
Note : `inet` IP4 version address.    
Note : `inet6` IP6 version address.   

`getaway address` $ ip router show
`getaway address old method` $ router   
`getaway address` $ netstat -r
 `website IP address ` $ host domainname  
`change connectivity of website` $ ping host_or_IP  