# Windows Security Event ID Reference

> A SOC analyst's quick reference for the Windows Security log. Event IDs are in the modern (Vista+) scheme.

## Logon / Logoff

| Event ID | Meaning | Why it matters |
|---|---|---|
| **4624** | Successful logon | Baseline; watch for odd times, types, source IPs |
| **4625** | Failed logon | Brute force / password spraying when repeated |
| **4634** | Logoff | Session end |
| **4647** | User-initiated logoff | — |
| **4648** | Logon using explicit credentials | RunAs, lateral movement |
| **4672** | Special privileges assigned (admin logon) | Track every admin session |
| **4778 / 4779** | RDP session connect / disconnect | Remote access tracking |

### Logon Types (field in 4624/4625) 📝

| Type | Meaning |
|---|---|
| 2 | Interactive (console) |
| 3 | Network (SMB, shares) |
| 4 | Batch (scheduled task) |
| 5 | Service |
| 7 | Unlock |
| 8 | NetworkCleartext (clear-text creds — suspicious) |
| 9 | NewCredentials (RunAs /netonly) |
| 10 | RemoteInteractive (RDP) |
| 11 | CachedInteractive |

## Account Management

| Event ID | Meaning |
|---|---|
| **4720** | User account created |
| **4722** | Account enabled |
| **4723 / 4724** | Password change / reset |
| **4725** | Account disabled |
| **4726** | Account deleted |
| **4728 / 4732 / 4756** | Member added to security group (incl. admin groups) |
| **4738** | User account changed |
| **4740** | Account locked out |
| **4767** | Account unlocked |

## Privilege & Process

| Event ID | Meaning |
|---|---|
| **4688** | New process created (enable command-line logging) |
| **4689** | Process exited |
| **4673 / 4674** | Privileged service / operation |
| **4697** | Service installed (persistence) |

## Policy / Log Tampering 📝

| Event ID | Meaning |
|---|---|
| **1102** | Security audit log cleared (big red flag) |
| **4719** | System audit policy changed |
| **4616** | System time changed (anti-forensics) |

## Kerberos / Authentication

| Event ID | Meaning |
|---|---|
| **4768** | TGT requested (AS-REQ) |
| **4769** | Service ticket requested (watch for Kerberoasting) |
| **4771** | Kerberos pre-auth failed |

## High-value alerts to build

- Many **4625** from one source → brute force / spraying.
- **4624** success right after many **4625** → possible compromise.
- **4720 + 4728** (new user added to admins) in quick succession.
- **1102** (log cleared) → investigate immediately.
- **4769** with RC4 encryption for many SPNs → Kerberoasting.
- **4688** spawning `powershell -enc`, `cmd /c`, `wscript` from Office apps.

> Tip: enable **Command-line process auditing** and **PowerShell Script Block Logging (4104)** to get real detection value out of 4688.
