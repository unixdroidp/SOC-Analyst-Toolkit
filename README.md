<div align="center">

# 🛡️ SOC Analyst Toolkit

### Detection queries, references and playbooks for blue-team / SOC work — by [UnixDroid](https://github.com/unixdroidp)

![SIEM](https://img.shields.io/badge/SIEM-Splunk-ff2b3a?style=for-the-badge&logo=splunk&logoColor=white)
![Blue Team](https://img.shields.io/badge/Blue%20Team-Detection%20%26%20IR-0d0d11?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-ff2b3a?style=for-the-badge)

</div>

---

A working reference for a **Security Operations Center (SOC) analyst** — the detections, event IDs, playbooks and cheat sheets you reach for during a shift. Built from hands-on SOC and SIEM/Splunk experience.

## 📂 What's inside

| Area | File | Use |
|---|---|---|
| 🔍 **Splunk** | [`splunk/detection-queries.md`](splunk/detection-queries.md) | Ready-to-adapt SPL for brute force, spraying, log tampering, exfil, beaconing |
| 🪟 **Windows** | [`windows/Windows-Event-IDs.md`](windows/Windows-Event-IDs.md) | Security Event ID reference + logon types + alert ideas |
| 🎯 **Reference** | [`reference/mitre-attack-quickref.md`](reference/mitre-attack-quickref.md) | MITRE ATT&CK tactics mapped to what you see in logs |
| ⚡ **Reference** | [`reference/triage-cheatsheet.md`](reference/triage-cheatsheet.md) | First-few-minutes alert triage flow |
| 📋 **Playbooks** | [`playbooks/incident-response-checklist.md`](playbooks/incident-response-checklist.md) | NIST/SANS IR lifecycle checklist |

## 🎯 Who this is for

- SOC analysts (Tier 1 / Tier 2) who want a fast on-shift reference
- Students preparing for blue-team / SOC roles
- Anyone learning detection engineering and incident response

## 🚀 How to use it

1. **Triage an alert** → start with [`reference/triage-cheatsheet.md`](reference/triage-cheatsheet.md).
2. **Hunt in Splunk** → adapt a query from [`splunk/detection-queries.md`](splunk/detection-queries.md).
3. **Understand a Windows event** → look it up in [`windows/Windows-Event-IDs.md`](windows/Windows-Event-IDs.md).
4. **Map the behavior** → check [`reference/mitre-attack-quickref.md`](reference/mitre-attack-quickref.md).
5. **Handle a confirmed incident** → follow [`playbooks/incident-response-checklist.md`](playbooks/incident-response-checklist.md).

## 🗂️ Structure

```
SOC-Analyst-Toolkit/
├── splunk/
│   └── detection-queries.md
├── windows/
│   └── Windows-Event-IDs.md
├── reference/
│   ├── mitre-attack-quickref.md
│   └── triage-cheatsheet.md
└── playbooks/
    └── incident-response-checklist.md
```

## ⚖️ Note

Detection queries are **starting points** — tune thresholds, field names and indexes to your own environment to reduce false positives. For defensive and educational use.

## 🤝 Contributing

Have a detection, event ID note or playbook improvement? Open an issue or PR.

---

<div align="center">

Made by **UnixDroid** · [github.com/unixdroidp](https://github.com/unixdroidp) · [unixdroid.com](https://unixdroid.com)

</div>
