# Subnetting Practice

Subnetting = dividing one network into smaller networks. For SOC work
this matters because alerts, logs and asset inventories are organised
by subnet — knowing which subnet a host belongs to tells you what it
should (and should not) be talking to.

## Core ideas

- An IPv4 address is 32 bits: network part + host part.
- CIDR notation `/24` means the first 24 bits are the network.
- Hosts per subnet = 2^(32 - prefix) - 2 (network + broadcast reserved).
- Private ranges (RFC 1918): 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.

## Quick table

| CIDR | Subnet mask | Total addresses | Usable hosts |
|------|-------------|-----------------|--------------|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 (point-to-point links) |

## Worked example

Network: 192.168.1.0/26
- Block size: 64 addresses per subnet
- Subnets: .0, .64, .128, .192
- For 192.168.1.70: falls in the .64 subnet
  - Network address: 192.168.1.64
  - Broadcast: 192.168.1.127
  - Usable range: 192.168.1.65 – 192.168.1.126

## Practice (answers below)

1. How many usable hosts in a /27?
2. What subnet does 10.0.5.200/24 belong to, and what is its broadcast?
3. A host is 172.16.3.45/28. What is its network address?
4. Why would a SOC analyst care that a workstation in the user VLAN
   is suddenly talking to the server VLAN on port 445?

## Answers

1. 30 usable hosts (32 total - 2).
2. Network 10.0.5.0, broadcast 10.0.5.255.
3. Block size 16; 45 falls in the .32 block, so network 172.16.3.32,
   broadcast 172.16.3.47.
4. SMB (445) from user VLAN to server VLAN outside normal file-share
   patterns can indicate lateral movement — subnet context turns a
   raw log line into a triage decision.

## Self-check

- [ ] I can compute usable hosts for any /24–/30 without a calculator.
- [ ] I can find network + broadcast for an address in under a minute.
- [ ] I can explain private vs public ranges and why NAT exists.
