For a simple DNS server, you can also use dnsmasq.  
Dnsmasq is a relatively light DNS and DHCP service that will turn your Raspberry pi to something akin of a router.  

`sudo apt install dnsmasq`  

These are the minimum edits that needs to be done on the configuration file.

`sudo vim /etc/dnsmasq.conf`

    no-resolv
    server=“Server to forward DNS request to”
    interface=“interface”
    listen-address=127.0.0.1,”private ip”

Please replace the things in quote with the appropriate values, without the double quotes.  
Server for DNS Forwarding can be public dns (such as 8.8.8.8 or 1.1.1.1) or private dns such as (127.0.0.1#5053) for Cloudflared DoH.