# Incident Response Checklist

> Based on the SANS / NIST SP 800-61 incident response lifecycle. A practical checklist for a SOC analyst working an incident.

## 1. Preparation (before anything happens)

- [ ] Asset inventory and network diagram up to date
- [ ] Logging enabled and forwarded to SIEM (endpoints, DCs, firewall, proxy)
- [ ] Contact list: IR team, management, legal, ISP, law enforcement
- [ ] Runbooks and escalation paths documented
- [ ] Backups tested and known-good images available
- [ ] Analyst tooling ready (SIEM, EDR, forensic tools, jump kit)

## 2. Detection & Analysis

- [ ] Triage the alert — is it a true positive?
- [ ] Record **who / what / when / where** (time, host, user, source IP)
- [ ] Determine entry vector (phishing, exploit, creds, insider)
- [ ] Scope it: how many hosts / accounts affected?
- [ ] Collect IoCs (hashes, IPs, domains, filenames)
- [ ] Classify severity and prioritize
- [ ] Open a ticket and start a timeline — document every action with timestamps

**Key questions**
- What is the attacker doing right now?
- Is data being exfiltrated?
- Is this spreading (lateral movement)?

## 3. Containment

### Short-term

- [ ] Isolate affected hosts (network quarantine, not power-off — preserve memory)
- [ ] Block malicious IPs/domains at the firewall/proxy
- [ ] Disable compromised accounts; force password resets
- [ ] Revoke suspicious sessions/tokens

### Long-term

- [ ] Apply patches / config changes to stop re-entry
- [ ] Rebuild rather than clean where root access is suspected
- [ ] Preserve evidence (disk/memory images, logs) before wiping

## 4. Eradication

- [ ] Remove malware, backdoors, web shells, scheduled tasks, rogue accounts
- [ ] Close the exploited vulnerability
- [ ] Scan the environment for the same IoCs
- [ ] Confirm persistence mechanisms are gone

## 5. Recovery

- [ ] Restore systems from known-good backups/images
- [ ] Rebuild and re-image where needed
- [ ] Monitor restored systems closely for re-infection
- [ ] Validate systems are functioning normally
- [ ] Gradually return to production

## 6. Post-Incident (Lessons Learned)

- [ ] Hold a review meeting within ~2 weeks
- [ ] Finalize the timeline and root-cause analysis
- [ ] What worked / what didn't?
- [ ] Update detections, runbooks and controls
- [ ] Share IoCs with threat intel / community
- [ ] Report to stakeholders (and regulators if required)

## Evidence handling notes

- Preserve **order of volatility**: memory → network state → running processes → disk → logs → archives.
- Hash evidence (SHA-256) and maintain **chain of custody**.
- Prefer isolation over shutdown — shutting down loses volatile memory.

## Severity quick guide

| Level | Example |
|---|---|
| Critical | Active ransomware, domain-wide compromise, data breach |
| High | Confirmed malware on a server, privileged account misuse |
| Medium | Single workstation malware, contained phishing click |
| Low | Blocked attack, policy violation, failed exploit attempt |
