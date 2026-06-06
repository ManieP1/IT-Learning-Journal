# Day 1 — Networking Basics

## What I did
- Found my own IP address using `ipconfig`
- Checked my default gateway (router)
- Tested network connection using `ping google.com`
- Looked up DNS information using `nslookup google.com`

---

## What I learned

### IP Address
An IP address is a unique number that identifies my device on a network. It allows my device to send and receive data.

Example:
- 192.168.x.x = local network IP (inside my home network)

---

### DNS (Domain Name System)
DNS translates website names (like google.com) into IP addresses so my device knows where to connect.

Without DNS, I would need to use IP addresses instead of website names.

DNS only translates names — it does not send data.

---

### Router (Default Gateway)
The router connects my home network to the internet. It sends and receives all network traffic between my devices and the internet.

It also assigns IP addresses to devices using DHCP.

---

### Ports
A port is a number that tells my device which application should receive network data.

- IP = which device
- Port = which application on that device

Example:
- Port 443 = secure websites (HTTPS)
- Port 80 = normal websites (HTTP)

Ports allow multiple applications (browser, Discord, games) to use the internet at the same time without mixing data.

---

## What I observed
- My IP address is automatically assigned when I connect to WiFi by my router (DHCP)
- My default gateway is usually my router (192.168.1.1)
- `ping google.com` works because DNS first translates the name into an IP address
- `nslookup google.com` shows the IP behind a domain name
- Multiple applications can use the internet at the same time because of ports

---

## Key understanding
I’m starting to understand that everything in networking is just devices finding each other using IP addresses. DNS just makes it easier by letting us use names instead of numbers.

---

## Mistakes / confusion I had
- I initially thought websites have their own unique port (which they dont)
- I thought DNS also sends data (it only translates names into IPs)

---

## Conclusion
When I open a website, DNS finds the IP address, the router sends the request to the internet, and ports make sure the response goes to the correct application on my device. This allows different applications to use the internet at the same time without confusion.
