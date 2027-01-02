# Lab Day 1 — The Packet Journey: From Laptop to Website

*2 January 2027 · Networking fundamentals, hands-on*

Today I traced, end to end, what actually happens between typing a website name and packets arriving — using only my own laptop and my own traffic.

## Tools used
- `ipconfig /all` — my adapter, gateway and DNS server
- `nslookup` — asking DNS directly, in the open
- `ping` — ICMP reachability and round-trip time
- `tracert` — every router hop on the path
- Wireshark + Npcap — the raw packets themselves

## What I found

### 1. Names vs addresses (DNS)
Routers route IP addresses, not names, so every visit starts with a DNS translation. My laptop asks a DNS server on a **private IP** (inside my local network) and gets back a **public IP** for the site. Private ranges (10.x, 172.16–31.x, 192.168.x) exist only inside local networks and are never routed on the public internet.

Security angle: DNS is a prime detection source. Malware almost always has to resolve its command server's name, so DNS logs expose infections, phishing domains and even data smuggled inside queries.

### 2. Ping — reachability and distance
Ping sends ICMP Echo Requests and times the replies. My average round trip to GitHub was **76 ms** with the path working end to end. Lesson: some servers block ICMP on purpose, so "ping fails" does not always mean "site is down."

### 3. Tracert — the journey, hop by hop
Traceroute sends packets with TTL 1, 2, 3…; each router that drops TTL to 0 reveals itself with an ICMP "time exceeded" reply. My route to GitHub was **16 hops, ~50 ms at the destination**:

- Local gateway first (the same box also served my DNS)
- Another private-IP hop = layered NAT, common on campus/apartment networks
- Then public IPs on my ISP's network
- Then Microsoft's backbone (`ntwk.msn.net`) — router names encoded the geography: Delhi → Mumbai → Pune
- Several `* * *` hops: routers that simply don't answer trace probes. Silence is not failure — later hops replied, so the packet got through.

The destination IP from `tracert` differed from the one `nslookup` returned. Big sites publish many IPs for one name and DNS load-balances the answers — which is also why blocking "the IP" of a large service rarely works.

### 4. Wireshark — DNS in the capture
I captured my own traffic on Wi-Fi, filtered with `dns.qry.name contains "wikipedia"`, and triggered a fresh lookup with `nslookup wikipedia.org`.

- Two responses came back from the DNS server, lengths 89 and 101 bytes: one **A** record (IPv4) and one **AAAA** record (IPv6). The AAAA answer is longer because IPv6 addresses are 16 bytes instead of 4.
- **Source port 53** on the responses = the DNS service's fixed, well-known port. My queries went *to* destination port 53.
- **Destination ports 54019 and 54020** on the responses = temporary ephemeral ports my laptop opened for the two lookups — sequential, one per query.
- Servers listen on fixed ports (53 DNS, 443 HTTPS, 22 SSH); clients use random high ports. Traffic to port 53 that isn't DNS, or DNS to a strange server, is a classic SOC red flag.
- I also saw background noise I never asked for — Windows services, browser prefetching, MDNS local discovery, and Xbox services I rarely use. That baseline chatter is what analysts learn so one weird domain stands out. I set the Xbox services to Manual startup.

Hygiene rule adopted from day one: capture only my own traffic, and publish findings — never raw `.pcap` files or screenshots showing MAC/IP addresses.

### 5. Wireshark — the TCP three-way handshake
Filtering with `tcp.flags.syn == 1` showed connection starts on port 443. Wireshark displays relative sequence numbers, so a fresh handshake reads:

1. `[SYN]` Seq=0 — client → server: "let's talk"
2. `[SYN, ACK]` Seq=0, Ack=1 — server → client: "okay, and I received yours"
3. `[ACK]` Seq=1, Ack=1 — client → server: "confirmed"

SYN/ACK in brackets are **flags**; Seq/Ack with numbers are **counters** (sequence number = my stream position; acknowledgement number = next byte I expect).

I decoded one full Info line:

```text
[TCP Retransmission] 443 → 61766 [SYN, ACK] Seq=0 Ack=1 Win=26883 Len=0 MSS=1400 SACK_PERM WS=256
```

- `443 → 61766` — server port to my ephemeral port (a different connection from the SYN I first clicked; different ephemeral port = different conversation)
- `Win=26883` — receive window: how much data the server can accept before waiting for acknowledgement (flow control)
- `Len=0` — handshake packets carry no data payload
- `MSS=1400` — maximum segment size the server can receive in one packet
- `SACK_PERM` — selective acknowledgement permitted: only missing pieces get resent, not everything
- `WS=256` — window scale factor, so the window can grow far beyond the old 65,535-byte limit
- `[TCP Retransmission]` — the SYN,ACK was sent again because my final ACK didn't arrive in time. One retransmission is normal; a flood means a bad connection.

## Self-check (my own words, corrected)
1. **Why did my DNS server have a private address while GitHub's was public?** The DNS server is a box on my local network with a private `10.` address — private addresses only exist inside local networks. GitHub is on the public internet, so it needs a public IP routers worldwide can reach.
2. **A tracert hop shows `* * *` but later hops reply — is the connection broken?** No. Those routers forward packets fine; they just don't reply to traceroute probes. Later hops replying proves the packet got through. Silence is not failure.
3. **Why did `github.com` give two different IPs in nslookup vs tracert?** Same domain both times — big sites publish many IPs for one name and DNS load-balances, so each lookup can return a different front door.

## Interview line
"What happens when you type a URL?" — DNS translation first (UDP port 53, A/AAAA records), then routing hop by hop through NAT, ISP and backbone networks, then a TCP three-way handshake and TLS session on port 443. I can now tell that story from my own capture, not a textbook.
