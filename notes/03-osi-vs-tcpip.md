# OSI vs TCP/IP — and how a packet travels

Study notes for SOC / network security foundations.

## The two models

The OSI model has 7 layers; the TCP/IP model used on the real internet
has 4. They describe the same journey at different levels of detail.

| OSI layer | TCP/IP layer | What happens | Example |
|---|---|---|---|
| 7 Application | Application | The app creates the request | HTTP, DNS, SMTP |
| 6 Presentation | Application | Formatting, encryption | TLS |
| 5 Session | Application | Opening/closing the conversation | Sessions, sockets |
| 4 Transport | Transport | End-to-end delivery, ports | TCP, UDP |
| 3 Network | Internet | Routing between networks, IP addresses | IP, ICMP |
| 2 Data Link | Network Access | Delivery on the local link, MAC addresses | Ethernet, Wi-Fi |
| 1 Physical | Network Access | Bits on the wire/air | Cables, radio |

## How a packet travels: laptop to website

1. **DNS** — the browser asks a DNS server to turn the domain name into
   an IP address (UDP port 53, sometimes TCP).
2. **TCP handshake** — for HTTPS, the laptop opens a TCP connection to
   port 443: SYN → SYN-ACK → ACK.
3. **TLS handshake** — certificates are checked and encryption keys are
   agreed, so the traffic that follows is private.
4. **Encapsulation** — each layer wraps the data: HTTP inside TLS,
   inside TCP segments, inside IP packets, inside Ethernet/Wi-Fi frames.
5. **Routing** — the home router swaps the laptop's private IP for the
   public IP (NAT) and forwards the packet hop by hop across the
   internet, each router choosing the next hop from its routing table.
6. **Reply** — the server responds the same way back; NAT maps the reply
   to the right device at home.

## Why this matters for SOC work

- **Ports tell you the service**: 53 DNS, 80 HTTP, 443 HTTPS, 22 SSH,
  3389 RDP. Odd ports or services are worth a second look in logs.
- **TCP vs UDP**: TCP is reliable and connection-based (web, SSH);
  UDP is fast and connectionless (DNS, streaming, gaming).
- **Where you look depends on the layer**: a phishing URL is layer 7,
  a port scan shows at layer 4, a spoofed MAC is layer 2.

## Quick self-check

- [ ] Explain SYN → SYN-ACK → ACK without notes
- [ ] Name the layer and port for DNS, HTTPS and SSH
- [ ] Trace a request from browser to server and back, naming NAT
