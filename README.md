# 🛡️ Home SOC Lab — Build, Secure & Defend a Linux Environment

A hands-on cybersecurity project where I built a small **Security Operations Center (SOC)** from scratch: I set up Linux servers, **secured and hardened** them, designed the network, added a **host firewall**, and finally deployed a **SIEM (Wazuh)** that **detects, classifies, and automatically responds to a live attack** using MITRE ATT&CK.

Each lab builds on the previous one — from securing a single server to detecting threats across the environment, mirroring the real workflow of a junior SOC / security analyst.

---

## 🧭 The journey
```
Lab 1 ─► Lab 2 ─► Lab 3 ─► Lab 4 ─► Lab 5 ─► Lab 6 ─► Lab 7 ─► Lab 8
 SSH      Harden   Static   Firewall  Wazuh    File      Vuln     Active
 keys     SSH      IP       + nmap    SIEM     Integrity Detect   Response
 ─────────────────────────────────   ──────────────────────────  ─────────
   SECURE THE SERVER · CONTROL ACCESS     MONITOR · DETECT · ASSESS  RESPOND
```

## 📂 The labs

| # | Lab | What it demonstrates |
|---|-----|----------------------|
| 🔑 1 | [SSH Key Authentication](./Lab-1-SSH-Key-Authentication) | Public-key login instead of passwords |
| 🛡️ 2 | [SSH Hardening](./Lab-2-SSH-Hardening) | Disable password & root SSH login |
| 🌐 3 | [Static IP with netplan](./Lab-3-Static-IP-Netplan) | Stable network addressing |
| 🧱 4 | [Host Firewall (UFW) + scan](./Lab-4-Host-Firewall-UFW) | Default-deny firewall, verified with `nmap` |
| 🚨 5 | [Wazuh SIEM + Threat Detection](./Lab-5-Wazuh-SIEM) | Deploy a SIEM, simulate & detect a brute-force attack |
| 🔎 6 | [File Integrity Monitoring](./Lab-6-File-Integrity-Monitoring) | Real-time file-tampering detection (diff, MITRE, compliance) |
| 🩺 7 | [Vulnerability Detection](./Lab-7-Vulnerability-Detection) | Scan for known vulnerabilities (CVEs), ranked by severity |
| 🛡️ 8 | [Active Response](./Lab-8-Active-Response) | Auto-block a brute-force attacker (detect → respond → recover) |

> Click any lab for its own step-by-step README with screenshots.

---

## 🗺️ Final architecture (Lab 5)
```
Laptop ──SSH / Dashboard──► wazuh-server (SIEM: indexer + server + dashboard)
                               │  private network (intnet)
                               ▼  192.168.56.10  ◄── events ──  192.168.56.11
                            victim-server (Wazuh agent)
```

## 🎯 Skills demonstrated
- **Linux administration** — Ubuntu Server, `systemd`, `netplan`, package management
- **System hardening** — SSH key auth, disabling password/root login, attack-surface reduction
- **Networking** — static IPs, private VM networks, connectivity troubleshooting
- **Defensive security** — host firewall (default-deny), verification with `nmap`
- **SIEM & detection** — Wazuh deployment, endpoint monitoring, log analysis
- **Threat detection** — attack simulation, alert triage, **MITRE ATT&CK** mapping
- **Vulnerability management** — CVE scanning and severity-based prioritization
- **Automated response** — Active Response that auto-blocks an attacker (detect → respond → recover)
- **Security mindset** — configure, then verify from an attacker's point of view

## 🧰 Tech stack
`Linux (Ubuntu)` · `VirtualBox` · `OpenSSH` · `netplan` · `UFW` · `nmap` · `Wazuh 4.14 (SIEM)` · `Active Response (firewall-drop)` · `CVE / CVSS` · `MITRE ATT&CK`

---

## 🚀 Next steps
Cloud SIEM — Microsoft Sentinel on Azure · Python log-analysis tooling.

---
*Cybersecurity learning project · 2026*
