# Network basics notes

Notes from learning networking. I write each one the way I'd say it out loud, so I remember it.

- IP address: where a device sits on the network. IPv4 looks like 192.168.1.20
- subnet mask + gateway: the mask says what's local, the gateway (the router, usually) is the way out
- DHCP: hands out IP addresses automatically. when it breaks, Windows gives itself 169.254.x.x
- DNS: turns names into IPs. "ping 8.8.8.8 works but google.com doesn't" = DNS problem
- ports worth knowing: 22 ssh, 53 dns, 80 http, 443 https, 3389 rdp
- commands I keep using: `ping`, `tracert`, `nslookup`, `ipconfig`, `ip a`

Want to try next:
- two VMs in VirtualBox pinging each other
- capture traffic in Wireshark and actually find a DNS request and a TCP handshake in it
