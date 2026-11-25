# Network basics notes

My notes while learning networking, written so I can explain each idea in an interview.

- **IP address:** the address of a device on a network. IPv4 looks like 192.168.1.20.
- **Subnet mask / gateway:** the mask says which addresses are local. The gateway (usually the router) is the way out to other networks.
- **DHCP:** gives devices an IP address automatically. If it fails, Windows may self-assign 169.254.x.x.
- **DNS:** turns names (example.com) into IP addresses. "Internet works by IP but not by name" points to DNS.
- **Ports:** 22 SSH, 53 DNS, 80 HTTP, 443 HTTPS, 3389 RDP.
- **Useful commands:** `ping`, `tracert` / `traceroute`, `nslookup`, `ipconfig` / `ip a`.

## Practice ideas I plan to do
- Build a small virtual network in VirtualBox with two VMs and ping between them
- Capture traffic with Wireshark and find a DNS request and a TCP handshake
