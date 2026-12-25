# Common Ports Cheat Sheet

Ports I should recognise on sight as a future SOC analyst. Knowing the normal service for a port makes the abnormal stand out in logs, firewall rules and packet captures.

| Port | Protocol | Service | What to watch for |
|------|----------|---------|-------------------|
| 20/21 | TCP | FTP (data/control) | Cleartext credentials and files; anonymous login attempts |
| 22 | TCP | SSH | Brute-force login attempts; logins from unusual locations |
| 23 | TCP | Telnet | Cleartext everything — should not exist on a modern network |
| 25 | TCP | SMTP | Spam relay abuse, spoofed sender addresses |
| 53 | UDP/TCP | DNS | Tunnelling/exfiltration via long or frequent queries; TCP fallback for large responses |
| 67/68 | UDP | DHCP | Rogue DHCP servers handing out bad gateway/DNS settings |
| 80 | TCP | HTTP | Cleartext web traffic; suspicious user-agents and paths in logs |
| 110 | TCP | POP3 | Cleartext mail retrieval |
| 143 | TCP | IMAP | Cleartext mail access (993 is the TLS version) |
| 389 | TCP/UDP | LDAP | Directory enumeration; 636 is LDAPS (TLS) |
| 443 | TCP | HTTPS | Encrypted web traffic — check certificate and SNI, not just the port |
| 445 | TCP | SMB | Lateral movement and ransomware spread (e.g. EternalBlue/WannaCry) |
| 3389 | TCP | RDP | Brute force and exposed remote desktops — a top initial-access route |
| 3306 | TCP | MySQL | Databases should never be internet-facing |
| 5432 | TCP | PostgreSQL | Same as above — internal only |
| 8080 | TCP | HTTP-alt / proxies | Admin panels and dev servers often hide here |

## Rules of thumb

- A port number is a convention, not a guarantee — malware can run any protocol on any port. Verify the actual protocol, not just the number.
- Cleartext protocols (FTP, Telnet, HTTP, POP3, IMAP) leak credentials; their TLS replacements are SFTP/FTPS, SSH, HTTPS, POP3S (995) and IMAPS (993).
- Inbound 22, 3389, 445, 3306 or 5432 from the internet is a finding until proven otherwise.
- Outbound traffic on odd ports (e.g. a workstation using 53 to a non-corporate resolver) deserves a second look.

## Practice

1. A firewall log shows an external IP repeatedly hitting TCP/3389. What is likely happening, and what two controls reduce the risk?
2. Why is blocking port 53 outbound not enough to stop DNS tunnelling if users can still reach an external resolver on 443?
3. A capture shows TLS on port 8443. Is that automatically suspicious? What would you check next?

Only scan or probe systems I own or have explicit permission to test.
