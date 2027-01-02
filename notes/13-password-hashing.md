# Password Hashing — Study Notes

Why we never store passwords in plain text, and what a SOC analyst
should check when a credential database leaks.

## Hashing vs encryption vs encoding

- **Encoding** (Base64, hex): reversible by design, no key, no secrecy.
  Base64 in a log is obfuscation, not protection.
- **Encryption** (AES): reversible with the key. Right for data you
  need to read back; wrong for passwords.
- **Hashing** (SHA-256): one-way. Same input always gives the same
  output, and you cannot run it backwards to recover the input.
  Verification works by hashing the login attempt and comparing.

## Why a fast hash is not enough

SHA-256 and MD5 were built to be fast, which helps an attacker
guessing billions of passwords per second on a GPU after a leak.

Password hashing functions are deliberately slow and tunable:
bcrypt, scrypt and Argon2id. Argon2id is the current first choice
for new systems; bcrypt is still widely accepted.

## Salts and peppers

- **Salt:** a unique random value stored beside each hash. It kills
  rainbow tables and stops two users with the same password from
  having identical hashes. Salts are not secret.
- **Pepper:** an extra secret value kept outside the database
  (for example in a secrets manager). A database-only leak then
  cannot be cracked offline without the pepper too.

## Attacks this defends against

1. **Rainbow tables** — precomputed hash lookups; defeated by salts.
2. **Dictionary / brute-force offline cracking** — slowed by
   bcrypt/Argon2id cost factors.
3. **Credential stuffing** — reusing leaked passwords elsewhere;
   hashing does not stop this, MFA and breach screening do.

## What to check in an investigation

- Which algorithm and cost factor were used? MD5/SHA-1/plain text
  means assume every password is recoverable.
- Were salts unique per user, or one global salt?
- Is there evidence of MFA, so a cracked password alone is not
  enough to log in?
- Force resets for affected accounts and watch for password-spray
  and stuffing patterns in authentication logs (many failures,
  then one success, from unusual locations).

## Key takeaway

Store passwords with a slow, salted hash (Argon2id or bcrypt),
never encrypt or encode them, and pair hashing with MFA — hashing
protects the stored copy, MFA protects the account when the
password itself is known.
