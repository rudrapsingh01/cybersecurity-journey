# Linux Permissions

Part of my networking + Linux foundations for SOC Analyst L1. File
permissions are one of the first things to check when something on a Linux
box behaves unexpectedly — or when an attacker has been there.

## The permission string

`ls -l` shows permissions like this:

```text
-rwxr-xr--  1 rudra rudra 4096 Dec 28 20:55 script.sh
drwxr-xr-x  2 rudra rudra 4096 Dec 28 20:55 notes
```

- First character: file type (`-` regular file, `d` directory, `l` symlink).
- Next three groups of three: owner, group, others.
- Each group: `r` read, `w` write, `x` execute; `-` means not granted.

For directories the meanings shift: `r` = list names, `w` = create/delete
entries, `x` = enter/traverse the directory. A directory with `r` but no
`x` lets you see filenames but not open them.

## Numeric (octal) form

Each permission has a value: `r` = 4, `w` = 2, `x` = 1. Add them per group.

| Octal | Meaning | Typical use |
|-------|---------|-------------|
| 755   | rwxr-xr-x | Programs, public directories |
| 644   | rw-r--r-- | Regular files, configs readable by all |
| 600   | rw------- | Private keys, secrets (SSH requires this) |
| 700   | rwx------ | Private directories (e.g. ~/.ssh) |
| 777   | rwxrwxrwx | Almost never correct — world-writable |

## Changing permissions and ownership

```bash
chmod 600 ~/.ssh/id_ed25519      # numeric form
chmod u+x script.sh              # symbolic: add execute for owner
chmod go-w file.txt              # remove write from group and others
chmod -R 755 ./site              # recursive — use carefully
chown rudra:rudra file.txt       # change owner and group
```

## Special bits (worth knowing for security)

- **SUID (4000)** — file runs as its owner, not the caller. Legitimate for
  `passwd`; a strange SUID binary is a classic privilege-escalation flag.
  Find them: `find / -perm -4000 -type f 2>/dev/null`
- **SGID (2000)** — runs as the file's group; on directories, new files
  inherit the directory's group.
- **Sticky bit (1000)** — on shared directories like `/tmp`, only a file's
  owner can delete it, even if the directory is world-writable.

## umask

New files start from 666 and directories from 777, minus the `umask`
(usually 022), giving 644 and 755. A umask of 027 makes new files
group-readable only — common on hardened servers.

## Security checks I will practise

1. World-writable files: `find / -perm -0002 -type f 2>/dev/null`
2. Unexpected SUID/SGID binaries compared against a known-good baseline.
3. Private keys and credential files readable by group/others (should be 600).
4. Cron scripts and systemd unit files writable by non-root users — an easy
   persistence and privilege-escalation route.
5. Ownership surprises: files in system paths owned by a regular user.

## Key takeaway

Least privilege is just permissions applied consistently: give each user,
group and service only the access it needs, and audit the exceptions —
SUID binaries, world-writable paths, loose key files — because attackers
look for exactly those.
