# MITRE ATT&CK Tactics — Study Notes

MITRE ATT&CK is a knowledge base of real adversary behaviour, organised by
**tactics** (the attacker's goal — the "why") and **techniques** (how they
achieve it — the "how"). For a SOC analyst it is the shared language for
describing an incident: instead of "something bad happened", you can say
"phishing for initial access, then credential dumping, then lateral movement".

## The 14 Enterprise tactics

| # | Tactic | ID | Attacker's goal |
|---|--------|----|-----------------|
| 1 | Reconnaissance | TA0043 | Gather information to plan the attack |
| 2 | Resource Development | TA0042 | Set up infrastructure, accounts, malware |
| 3 | Initial Access | TA0001 | Get into the network (phishing, exploits, valid accounts) |
| 4 | Execution | TA0002 | Run malicious code on a system |
| 5 | Persistence | TA0003 | Survive reboots and credential changes |
| 6 | Privilege Escalation | TA0004 | Gain higher-level permissions |
| 7 | Defense Evasion | TA0005 | Avoid detection (disable tools, obfuscate, clear logs) |
| 8 | Credential Access | TA0006 | Steal account names and passwords |
| 9 | Discovery | TA0007 | Learn the environment (users, hosts, shares) |
| 10 | Lateral Movement | TA0008 | Move to other systems in the network |
| 11 | Collection | TA0009 | Gather data of interest |
| 12 | Command and Control | TA0011 | Communicate with compromised systems |
| 13 | Exfiltration | TA0010 | Steal data out of the network |
| 14 | Impact | TA0040 | Disrupt, destroy or manipulate (e.g. ransomware encryption) |

An attack does not have to use every tactic, and tactics can repeat — an
attacker may do Discovery again after each Lateral Movement hop.

## Techniques I should recognise first

- **Phishing (T1566)** — Initial Access. The most common entry point; check
  sender, links and attachments before anything else.
- **Valid Accounts (T1078)** — Initial Access / Persistence. Stolen or weak
  credentials used to log in "legitimately"; look for impossible travel and
  odd login hours.
- **PowerShell (T1059.001)** — Execution. Legitimate tool, heavily abused;
  encoded commands and download cradles are red flags.
- **OS Credential Dumping (T1003)** — Credential Access. Extracting hashes
  from LSASS or SAM; one of the highest-severity host alerts.
- **Remote Services: RDP / SMB (T1021.001 / T1021.002)** — Lateral Movement.
  Watch ports 3389 and 445 between workstations that should not talk.
- **Data Encrypted for Impact (T1486)** — Impact. Ransomware behaviour:
  mass file modification plus ransom notes.

## How this connects to my earlier notes

- Windows Event IDs map to tactics: 4625 (failed logon) can be Credential
  Access brute force; 4672 (special privileges) relates to Privilege
  Escalation; 1102 (audit log cleared) is classic Defense Evasion.
- The common-ports cheat sheet helps spot Command and Control and Lateral
  Movement traffic on unexpected ports.
- SSH hardening reduces Initial Access and Persistence options on Linux.

## Using ATT&CK in a SOC investigation

1. **Classify the alert** — which tactic and technique does it match?
2. **Look backwards** — what must have happened before this stage? (If there
   is Lateral Movement, there was probably Credential Access earlier.)
3. **Look forwards** — what is the attacker likely to do next, and can we
   block it before Collection or Exfiltration?
4. **Write it up in ATT&CK terms** — clear, standard language that any
   analyst or manager can follow.

## Practice exercise

Take a sample phishing scenario and map each step to a tactic and technique:
the email (Initial Access, T1566), the macro running (Execution), the
registry run key (Persistence), the LSASS dump (Credential Access), RDP to a
server (Lateral Movement), and files leaving over HTTPS (Exfiltration).
Being able to narrate an attack this way is exactly what SOC interviews test.
