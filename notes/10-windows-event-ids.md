# Windows Event IDs for SOC Analysts

Windows logs are one of the main sources a SOC analyst triages.
Knowing the high-value Event IDs means you can read a log line and
immediately know what kind of activity it describes, instead of
guessing from the message text.

## Where the logs live

- **Security log** — logons, account changes, privilege use.
  This is the most important log for detection.
- **System log** — services, drivers, unexpected shutdowns.
- **Application log** — application errors and crashes.
- View them locally with Event Viewer (`eventvwr.msc`) or query
  them with PowerShell: `Get-WinEvent -LogName Security -MaxEvents 20`

## Logon events (Security log)

| Event ID | Meaning | Why it matters |
|---|---|---|
| 4624 | Successful logon | Baseline of who logged in, when, and how |
| 4625 | Failed logon | Brute-force and password-spraying attempts |
| 4634 | Logoff | Session end; pair with 4624 for session length |
| 4647 | User-initiated logoff | Distinguishes a clean logoff from a timeout |
| 4672 | Special privileges assigned | Admin-equivalent logon — watch closely |
| 4740 | Account locked out | Often follows repeated 4625 failures |

### Logon types worth memorising

The `Logon Type` field inside 4624/4625 changes the meaning:

- **Type 2** — Interactive (at the keyboard)
- **Type 3** — Network (SMB, shared folders, some remote tools)
- **Type 10** — RemoteInteractive (RDP)
- **Type 5** — Service logon
- **Type 7** — Unlock workstation

A Type 10 logon at 3 a.m. from an unfamiliar source IP is a very
different signal from a Type 2 logon during work hours.

## Account and group changes

| Event ID | Meaning |
|---|---|
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Password reset attempted for another account |
| 4728 | Member added to a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 4756 | Member added to a universal group |

Adding a user to **Domain Admins** (4728) or the local
**Administrators** group (4732) is a classic privilege-escalation
step, so these events should always be explainable by a change
ticket.

## Process and service events

| Event ID | Meaning | Note |
|---|---|---|
| 4688 | New process created | Needs audit policy enabled; includes command line if configured |
| 4697 | Service installed (Security log) | New services are a common persistence method |
| 7045 | Service installed (System log) | Same signal, different log — collect both |
| 4104 | PowerShell script block logging | Shows the actual script content that ran |

## What to check when triaging

1. **4625 spikes** — many failures for one account (brute force)
   or one failure each for many accounts (password spraying).
2. **4624 after 4625s** — failures followed by a success from the
   same source can mean the password was eventually guessed.
3. **4672 + 4728/4732 together** — an admin logon followed by a
   group change is worth escalating if it is not planned work.
4. **Source IP and workstation name** — always check where the
   logon came from, not just which account it used.
5. **Time patterns** — logons outside a user's normal hours or
   from a new location are anomalies even if they succeed.

## Practice drill (own lab only)

On a Windows VM you own, generate these events yourself and find
them in Event Viewer: a failed logon (4625), a successful logon
(4624), creating a test user (4720), and adding it to a local
group (4732). Reading your own generated logs is the fastest way
to make the IDs stick.

## Key takeaway

For SOC L1 work, start with 4624, 4625, 4672, 4740 and the
account/group change IDs. If you can explain what each one means
and what an attacker abusing it would look like, you can triage
most Windows authentication alerts.
