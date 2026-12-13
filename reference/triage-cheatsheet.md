# Alert Triage Cheat Sheet

> A fast reference for the first few minutes of working an alert.

## The triage loop

1. **Validate** — is the alert a true or false positive?
2. **Scope** — one host or many? one account or many?
3. **Enrich** — reputation of IPs/domains/hashes, asset owner, user role.
4. **Decide** — close (FP), escalate, or start IR.
5. **Document** — timestamp every step.

## Quick enrichment sources

| Artifact | Check against |
|---|---|
| IP address | AbuseIPDB, GreyNoise, internal allow/block lists, geo |
| Domain | VirusTotal, URLScan, WHOIS age (new = suspicious) |
| File hash | VirusTotal, internal hash DB |
| Email sender | SPF/DKIM/DMARC result, display-name spoofing |
| User | Role, normal working hours, normal location |

## Phishing email triage

- [ ] Check sender address vs display name
- [ ] SPF / DKIM / DMARC pass?
- [ ] Hover links — mismatched or look-alike domain?
- [ ] Attachment type (macro doc, ISO, HTML, script)?
- [ ] Detonate URL/attachment in a sandbox
- [ ] Search the mail gateway for other recipients
- [ ] If malicious: block sender/URL, purge from mailboxes, reset affected users

## Suspicious logon triage

- [ ] Logon type (interactive, network, RDP)?
- [ ] Source IP — internal, VPN, or unknown external?
- [ ] Time — within the user's normal hours?
- [ ] Geo-impossible travel (two far-apart logins close in time)?
- [ ] Preceded by many failures (brute force)?
- [ ] Privileged account?

## Malware alert triage

- [ ] What detection fired (signature, behavior, EDR)?
- [ ] Process tree — parent/child relationship
- [ ] Command line arguments
- [ ] Network connections made
- [ ] Persistence created?
- [ ] Is it contained (quarantined) or still running?

## False-positive red flags (common benign causes)

- Vulnerability scanners / internal pentest
- Admin scripts and software deployment tools
- Backup jobs and service accounts
- New but legitimate software rollouts

> When in doubt, **escalate** — a missed true positive costs far more than a double-checked false positive.
