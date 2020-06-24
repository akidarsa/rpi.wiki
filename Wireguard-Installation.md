Wireguard is a small VPN application that is getting very famous. It is pretty lightweight although the server configuration is quite high-level.

This is a simple guide to install Wireguard on the Raspberry Pi.
Since the Raspberry Pi kernel does not have Wireguard baked into the kernel, we need to get it from the Debian repository.

The commands below should be done as root

# The Installation

## Add the Debian repository  
`echo "deb http://deb.debian.org/debian/ unstable main" > /etc/apt/sources.list.d/unstable.list`  
`printf 'Package: *\nPin: release a=unstable\nPin-Priority: 90\n' > /etc/apt/preferences.d/limit-unstable`  
`apt install dirmngr`  
`wget -O - https://ftp-master.debian.org/keys/archive-key-$(lsb_release -sr).asc | sudo apt-key add -`  

## Update the repository and install Wireguard  
`apt update`  
`apt install wireguard`

## Create the initial Wireguard configuration  
`cd /etc/wireguard`

This ensures that the wireguard folder is protected
`umask 077`

Create the peer and server keys  
`wg genkey | tee peer_privatekey | wg pubkey > peer_publickey`  
`wg genkey | tee server_privatekey | wg pubkey > server_publickey`

Generate the QR Code to be read by client  
`qrencode -t ansiutf8 < /etc/wireguard/peer1.conf`

## Server Side configuration
Allow IPv4 Port Forwarding  
`perl -pi -e 's/#{1,}?net.ipv4.ip_forward ?= ?(0|1)/net.ipv4.ip_forward = 1/g' /etc/sysctl.conf`

The command below should return 1 if the command above is executed successfully  
`sysctl net.ipv4.ip_forward `

Secure and Enable wireguard  
      systemctl enable wg-quick@wg0
      chown -R root:root /etc/wireguard/
      chmod -R og-rwx /etc/wireguard/*
      wg-quick up wg0

### Initial Server Config  
      [Interface]
      Address = 10.10.10.1/24
      ListenPort = “Port”
      PrivateKey = “Private Key”

      PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
      PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D       FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o wlan0 -j MASQUERADE

      [Peer]
      PublicKey = “Public Key”
      AllowedIPs = 10.10.10.2/32
      #PersistentkeepAlive = 60

I have created a script that will allow you to create future peers easily. The script will look at the latest number of peer, generate the required keys, add the keys to the peer and server config files and finally generate the QR code.  
To ensure that there will be no problems, the script will start from Peer 5.

[Download Here](https://github.com/akidarsa/rpi/blob/master/Create_wg_peer.sh)

Reference:
https://www.reddit.com/r/pihole/comments/bnihyz/guide_how_to_install_wireguard_on_a_raspberry_pi/