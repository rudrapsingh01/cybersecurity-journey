# SSH Hardening

SSH (Secure Shell) is how admins remotely manage Linux servers — and one of the first services attackers scan for. Hardening it is a core SOC / sysadmin skill: most SSH compromises come from weak passwords and default settings, not exotic exploits.

## How SSH authentication works

1. Client connects to the server (default TCP port 22).
2. Server presents its host key; the client checks it against `~/.ssh/known_hosts` to detect man-in-the-middle attacks.
3. User authenticates — by password, or preferably by public-key cryptography.
4. With key auth, the private key never leaves the client; the server only stores the public key in `~/.ssh/authorized_keys`.

Generate a key pair on the client:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
ssh-copy-id user@server        # installs the public key on the server
ssh user@server                # log in with the key
```

Ed25519 is preferred over RSA today: shorter keys, faster, and strong security.

## The hardening checklist

Server settings live in `/etc/ssh/sshd_config`. After editing, restart the service (`sudo systemctl restart ssh`) — but keep your current session open until you confirm a new login works, so you do not lock yourself out.

| Setting | Recommended | Why |
|---|---|---|
| `PermitRootLogin` | `no` | Forces login as a normal user, then `sudo` — root is the first username attackers try |
| `PasswordAuthentication` | `no` | Keys only; removes password brute-forcing entirely |
| `PubkeyAuthentication` | `yes` | Explicitly enable key-based login |
| `Port` | non-default (e.g. 2222) | Cuts automated scan noise; obscurity only, not real security |
| `MaxAuthTries` | `3` | Limits guesses per connection |
| `LoginGraceTime` | `30` | Kicks slow, unauthenticated connections |
| `AllowUsers` | list specific users | Whitelist who may log in at all |
| `X11Forwarding` | `no` | Disable unless genuinely needed |
| `ClientAliveInterval` | `300` | Drops idle sessions after a timeout |

Also:

- Protect the private key with a passphrase and file permissions `600`; `~/.ssh` should be `700`. SSH refuses keys that are readable by others.
- Keep the system patched — OpenSSH vulnerabilities do appear.
- Consider fail2ban: it watches auth logs and temporarily bans IPs after repeated failures.

## What attacks look like in the logs

Failed and successful SSH logins are logged in `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (RHEL family):

```bash
grep "Failed password" /var/log/auth.log | tail
grep "Accepted" /var/log/auth.log | tail
```

Red flags a SOC analyst looks for:

- Hundreds of `Failed password` lines from one IP in minutes — brute force / password spraying.
- Many different usernames tried from one IP — credential stuffing or user enumeration.
- A successful `Accepted password` right after a burst of failures — possible compromise, investigate immediately.
- Logins at unusual hours or from unexpected countries for that user.

## Key takeaways

- Key-based auth + `PasswordAuthentication no` removes the biggest SSH risk in one move.
- Never allow direct root login; use a named user with `sudo` so actions are attributable.
- Changing the port reduces noise but is not a security control by itself.
- The auth log is where SSH attacks are visible — knowing `Failed password` vs `Accepted` lines is basic log-analysis skill.

## Practice ideas

- On a lab VM, set up key auth, disable password login, and confirm you can still get in.
- Run `grep` counts on `/var/log/auth.log` to find the most common failed usernames.
- Install fail2ban in the lab and watch it ban a test IP after repeated failures.
