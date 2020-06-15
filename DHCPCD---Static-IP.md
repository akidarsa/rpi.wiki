To configure the static IP, you would need to configure the dhcpcd.conf file located in /etc.  
This has been the case since the release of Debian Jessie.  

`sudo vim /etc/dhcpcd.conf`

You can add the appropriate interface such as eth0, wlan0 etc.  
Such as:

    interface wlan0  
           static ip_address=192.168.1.245/24  
           static routers=192.168.1.1  
           static domain_name_servers=127.0.0.1  