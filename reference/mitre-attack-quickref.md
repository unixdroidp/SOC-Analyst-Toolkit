# MITRE ATT&CK — SOC Quick Reference

> The 14 Enterprise tactics (the "why") with common techniques (the "how") a SOC analyst sees most. Use this to map alerts to attacker behavior.

| # | Tactic | What the attacker wants | Common techniques to watch |
|---|---|---|---|
| 1 | **Reconnaissance** | Gather info on the target | Active scanning, phishing for info, OSINT |
| 2 | **Resource Development** | Build infrastructure | Register domains, buy/compromise accounts |
| 3 | **Initial Access** | Get a foothold | Phishing, valid accounts, exploit public-facing app, external remote services |
| 4 | **Execution** | Run their code | PowerShell, WMI, scheduled task, malicious macros, mshta |
| 5 | **Persistence** | Survive reboots/logoff | Run keys, services, scheduled tasks, new accounts, WMI subscriptions |
| 6 | **Privilege Escalation** | Gain higher rights | Token manipulation, UAC bypass, exploit, SUID/sudo abuse |
| 7 | **Defense Evasion** | Avoid detection | Clear logs, obfuscation, disable tools, masquerading, LOLBins |
| 8 | **Credential Access** | Steal credentials | LSASS dump (Mimikatz), Kerberoasting, brute force, keylogging |
| 9 | **Discovery** | Learn the environment | Account/network/share discovery, `whoami`, `net` commands |
| 10 | **Lateral Movement** | Move to other hosts | PsExec, RDP, SMB, pass-the-hash, WinRM |
| 11 | **Collection** | Gather target data | Screen capture, keylogging, staged archives |
| 12 | **Command and Control** | Remote control | HTTP/HTTPS/DNS C2, beaconing, web shells |
| 13 | **Exfiltration** | Steal the data out | Over C2 channel, to cloud storage, DNS tunneling |
| 14 | **Impact** | Disrupt / destroy | Ransomware (data encrypted), wiping, defacement, DoS |

## Detection mapping examples

| You see... | Likely tactic | ATT&CK-ish ID |
|---|---|---|
| `powershell -enc ...` from Word | Execution | T1059.001 |
| LSASS access by non-system process | Credential Access | T1003.001 |
| Security log cleared (Event 1102) | Defense Evasion | T1070.001 |
| New service installed (Event 4697) | Persistence | T1543.003 |
| Many 4769 with RC4 | Credential Access (Kerberoasting) | T1558.003 |
| PsExec service on a remote host | Lateral Movement | T1021.002 |
| Regular beacon to one domain | Command & Control | T1071 |
| Files mass-renamed + ransom note | Impact | T1486 |

## How a SOC uses ATT&CK

1. **Map alerts** to tactics/techniques to understand attacker intent.
2. **Find gaps** — which techniques have no detection coverage?
3. **Prioritize** detections for techniques common in your threat model.
4. **Communicate** findings in a shared language across the team.

> Pair this with the Windows Event ID reference and Splunk queries in this repo to go from "an alert fired" to "here's what stage the attacker is at."
