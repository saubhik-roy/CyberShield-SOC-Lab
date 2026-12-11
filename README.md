# CyberShield – SOC & Digital Forensics Lab

A hands-on home lab where I practise Security Operations Centre (SOC)
workflows: endpoint monitoring, log analysis, threat detection and
digital forensics fundamentals, using Wazuh SIEM.

## Lab environment

| Component | Details |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Server OS | Ubuntu Server 24.04.3 LTS |
| Endpoint | Windows 10 (Wazuh agent) |
| Virtualisation | Oracle VirtualBox |
| Tools | PowerShell, Linux command line |

## Architecture

![Lab architecture](screenshots/architecture.png)

## Current progress

- [x] Deployed and configured Wazuh on Ubuntu Server
- [x] Integrated a Windows 10 endpoint with the Wazuh server
- [x] Collecting endpoint security events
- [ ] Simulated attack scenarios with alert analysis
- [ ] Custom detection rules
- [ ] Investigation write-ups

## Planned experiments

1. Failed logon attempts (Windows event ID 4625)
2. Suspicious PowerShell activity
3. File integrity monitoring
4. Sysmon integration and custom detection rules
5. Mapping detections to MITRE ATT&CK

## Repository structure

| Folder | Contents |
|---|---|
| `config/` | Sanitised configuration notes |
| `detection-rules/` | Custom Wazuh rules |
| `docs/` | Setup and monitoring documentation |
| `investigation-notes/` | Alert investigation notes |
| `reports/` | Incident-style reports |
| `screenshots/` | Dashboard and alert evidence |

## Skills practised

SIEM deployment · Endpoint monitoring · Windows event log analysis ·
Linux administration · PowerShell · Alert triage

## Disclaimer

This project runs in a controlled, self-managed virtual lab for
educational and defensive cybersecurity learning only.

---
Author: Saubhik Roy · [LinkedIn](https://www.linkedin.com/in/saubhik-roy)
