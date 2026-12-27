# TLS Handshake — Study Notes

TLS (Transport Layer Security) is what turns HTTP into HTTPS. It gives three
things: confidentiality (encryption), integrity (tampering is detected), and
authentication (the server proves who it is with a certificate). Current
versions are TLS 1.2 and TLS 1.3; SSL and TLS 1.0/1.1 are deprecated.

## The problem TLS solves

- Anyone on the path (ISP, public Wi-Fi, a compromised router) can read or
  modify plain HTTP traffic.
- The client needs to agree on encryption keys with the server without ever
  sending those keys in the clear.
- The client needs proof it is talking to the real server, not an impostor.

## TLS 1.3 handshake (simplified)

1. **ClientHello** — the client sends supported TLS versions, cipher suites,
   and a key share (its half of a Diffie-Hellman exchange).
2. **ServerHello** — the server picks the version and cipher suite and sends
   its own key share. Both sides can now derive the same shared secret.
3. **Certificate + CertificateVerify** — the server sends its certificate
   (identity, public key, signed by a Certificate Authority) and proves it
   holds the matching private key by signing the handshake transcript.
4. **Finished** — both sides send a MAC over the handshake so far. If anything
   was altered in transit, the check fails and the connection is dropped.
5. Application data now flows encrypted with symmetric keys (for example
   AES-GCM or ChaCha20-Poly1305).

TLS 1.3 needs only one round trip before data flows; TLS 1.2 needed two and
allowed weaker options that 1.3 removed.

## Key ideas to remember

- **Asymmetric crypto** (RSA / ECDHE) is used at the start to authenticate and
  agree on keys; **symmetric crypto** (AES) does the bulk encryption because
  it is much faster.
- **Forward secrecy**: with ephemeral Diffie-Hellman (ECDHE), each session
  uses fresh keys, so stealing the server's long-term private key later does
  not decrypt old recorded traffic.
- **Certificate chain**: the browser trusts a root CA, which signs an
  intermediate CA, which signs the site's certificate. If any link fails, or
  the name/expiry does not match, the browser warns.
- **SNI (Server Name Indication)**: the client states which hostname it wants
  in the ClientHello, so one IP can host many HTTPS sites. SNI is sent in
  plain text in TLS 1.2/1.3, which is why network monitors can see which site
  was visited even though the content is encrypted.

## Why this matters for SOC work

- Encrypted traffic hides payloads, so detection leans on metadata: SNI,
  certificate details, JA3/JA4 fingerprints, connection timing and sizes.
- Attackers abuse TLS too: self-signed or newly registered certificates,
  lookalike domains with valid certificates, and C2 traffic over HTTPS.
- Useful checks when triaging a suspicious connection: certificate issuer and
  age, domain age, whether the SNI matches the destination, and whether the
  TLS fingerprint matches known malware tooling.
- A sudden drop in TLS version or a weak cipher suite in logs can signal a
  misconfigured or downgraded connection worth investigating.

## Quick self-check

1. Why is symmetric encryption used for the data instead of RSA?
2. What does forward secrecy protect against?
3. What can a network monitor still see in an HTTPS connection?
4. Why does a valid certificate not guarantee a site is safe?
