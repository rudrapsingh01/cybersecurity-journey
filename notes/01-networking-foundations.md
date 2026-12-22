# Networking Foundations — Study Notes

## OSI vs TCP/IP model

| OSI layer | TCP/IP layer | Examples |
|---|---|---|
| Application | Application | HTTP, DNS, DHCP, SMTP |
| Presentation | Application | TLS, encoding |
| Session | Application | Session management |
| Transport | Transport | TCP, UDP |
| Network | Internet | IP, ICMP, routing |
| Data Link | Network Access | Ethernet, MAC addresses, switches |
| Physical | Network Access | Cables, signals, hubs |

## Key protocols

- **DNS (UDP/TCP 53)** — translates domain names to IP addresses. Record types: A, AAAA, CNAME, MX, TXT. Security angle: DNS tunnelling, cache poisoning, typosquatting.
- **DHCP (UDP 67/68)** — assigns IP addresses automatically (DORA: Discover, Offer, Request, Acknowledge). Security angle: rogue DHCP servers, DHCP starvation.
- **HTTP (TCP 80) / HTTPS (TCP 443)** — web traffic; HTTPS adds TLS encryption and certificate-based authentication.
- **TCP** — connection-oriented, reliable, ordered (three-way handshake: SYN, SYN-ACK, ACK). Security angle: SYN flood, port scanning.
- **UDP** — connectionless, fast, no delivery guarantee. Used by DNS, DHCP, streaming, VoIP.
- **ICMP** — diagnostics (ping, traceroute). Security angle: ping sweeps, ICMP tunnelling.

## What happens when I open a website

1. Browser checks cache, then queries DNS for the domain's IP address.
2. TCP three-way handshake with the server (SYN → SYN-ACK → ACK).
3. TLS handshake for HTTPS: certificates verified, session keys exchanged.
4. HTTP request sent; server responds with HTML/CSS/JS.
5. Browser renders the page; connection closed or kept alive.

## Commands to practise

```bash
ipconfig / ifconfig      # local IP configuration
ping <host>              # ICMP reachability
tracert / traceroute     # path to a host
nslookup <domain>        # DNS lookup
netstat -ano             # active connections and listening ports
arp -a                   # ARP cache (IP to MAC mappings)
```

## To learn next

- Subnetting and CIDR notation
- How switches, routers and firewalls differ
- Reading a Wireshark capture of a DNS + HTTP exchange
