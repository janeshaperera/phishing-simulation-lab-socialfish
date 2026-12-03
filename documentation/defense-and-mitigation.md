# Defense, MFA & Security Awareness Takeaways

*(General defensive security principles learned from the phishing simulation lab)*

## 1. Why Credential Harvesting Succeeds

Phishing pages succeed when they convincingly replicate trusted login interfaces (such as social networks or corporate portals) and trick users into submitting credentials without verifying the destination domain.

## 2. Role of Multi-Factor Authentication (MFA)

- **Traditional MFA (TOTP / Authenticator Apps):** Adds a time-based second factor, raising the bar against password-only replay. However, real-time adversary-in-the-middle (AiTM) proxies can still relay OTPs if users are tricked.
- **Phishing-Resistant MFA (FIDO2 / WebAuthn / Passkeys):** Cryptographically binds authentication to the legitimate origin domain. Even if a user visits a cloned lookalike page, the browser or security key will not complete authentication for an unauthorized domain.

## 3. Security Awareness & Technical Controls

- **Domain Inspection:** Train users to inspect the full domain name and HTTPS certificate context before entering credentials.
- **Password Managers:** Encourage password manager usage, as autofill refuses to populate credentials on mismatched domains.
- **Email & Link Filtering:** Deploy DMARC/DKIM/SPF, link-rewriting/inspection, and threat intelligence to block phishing lures before they reach users.
- **Monitoring & Response:** Monitor for impossible travel, unfamiliar device logins, and suspicious OAuth/session grants.
