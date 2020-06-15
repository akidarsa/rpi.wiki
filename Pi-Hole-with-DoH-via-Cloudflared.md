This is a guide on how to install Pi-Hole with DNS over HTTPS (DoH) using the cloudflared daemon.

# Pi-Hole Installation
This should be pretty simple and intuitive.
Go to the website and follow the install instruction.

# Cloudflared Installation
## Obtaining the Daemon

* For Raspberry Pi 3 and later board

`wget https://bin.equinox.io/c/VdrWdbjqyF/cloudflared-stable-linux-arm.tgz`  
`tar -xvzf cloudflared-stable-linux-arm.tgz`  
`sudo cp ./cloudflared /usr/local/bin`  
`sudo chmod +x /usr/local/bin/cloudflared`  
`cloudflared -v`  

* For Raspberry Pi 2 or older board

`wget https://bin.equinox.io/a/4SUTAEmvqzB/cloudflared-2018.7.2-linux-arm.tar.gz`  
`tar -xvzf cloudflared-2018.7.2-linux-arm.tar.gz`  
`sudo cp ./cloudflared /usr/local/bin`  
`sudo chmod +x /usr/local/bin/cloudflared`  
`cloudflared -v`  

## Configuring Cloudflared to run on startup

`sudo useradd -s /usr/sbin/nologin -r -M cloudflared`  
`sudo vim /etc/default/cloudflared`  

Add these lines on to the file  
`# Commandline args for cloudflared`  
`CLOUDFLARED_OPTS=--port 5053 --upstream https://1.1.1.1/dns-query --upstream https://1.0.0.1/dns-query`  
And then save and close the file  

`sudo chown cloudflared:cloudflared /etc/default/cloudflared`  
`sudo chown cloudflared:cloudflared /usr/local/bin/cloudflared`

`sudo vim /etc/systemd/system/cloudflared.service. `

Add these lines on to the file  
`[Unit]`  
`Description=cloudflared DNS over HTTPS proxy`  
`After=syslog.target network-online.target`  
  
`[Service]`  
`Type=simple`  
`User=cloudflared`  
`EnvironmentFile=/etc/default/cloudflared`  
`ExecStart=/usr/local/bin/cloudflared proxy-dns $CLOUDFLARED_OPTS`  
`Restart=on-failure`  
`RestartSec=10`  
`KillMode=process`  
  
`[Install]`  
`WantedBy=multi-user.target`  
And then save and close the file  

`sudo systemctl enable cloudflared`  
`sudo systemctl start cloudflared`  
`sudo systemctl status cloudflared `

Above code is obtained from  
`https://docs.pi-hole.net/guides/dns-over-https/`