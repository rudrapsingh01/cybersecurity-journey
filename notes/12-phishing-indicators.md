# Phishing Indicators — Study Notes

Phishing is a social-engineering attack that tricks a person into revealing
credentials, approving a payment, or running malware. For a SOC analyst,
the job is to spot the indicators quickly and decide: block, escalate, or
close as benign.

## Sender indicators

- Display name matches a trusted brand, but the actual address does not.
- Look-alike domains: extra letters, swapped characters, or a different
  top-level domain (for example, a brand name on a free-mail domain).
- Reply-To address differs from the From address.
- SPF, DKIM, or DMARC authentication failures in the message headers.

## Content indicators

- Urgency and threats: account closure, missed payment, legal action.
- Generic greeting instead of the recipient's name.
- Requests for passwords, OTPs, or payment outside normal process.
- Spelling and grammar that do not match the claimed sender's usual style.
- Unexpected attachment, especially macro-enabled Office files, archives,
  or HTML attachments that open a fake login page.

## Link indicators

- Hover text shows one domain, the real URL points somewhere else.
- URL shorteners hiding the final destination.
- Login pages on domains that are not the real service domain.
- IP addresses or long random subdomains in place of a normal hostname.

## Triage checklist (SOC L1)

1. Preserve the original email and full headers; do not delete it.
2. Check sender domain, authentication results, and Reply-To.
3. Extract URLs and attachment hashes; check reputation without clicking
   or opening them on a production machine.
4. Search mail logs: who else received it, and did anyone click or reply?
5. Block the sender domain / URL at the gateway if confirmed malicious.
6. Escalate with evidence: headers, URLs, hashes, affected users, timeline.

## Key rule

Legitimate services do not ask for passwords or OTPs by email. When in
doubt, verify through a separate channel — call the sender on a known
number or open the official site directly, never via the email link.
