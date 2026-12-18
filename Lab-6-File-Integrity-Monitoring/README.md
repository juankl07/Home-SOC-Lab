# 🔎 Lab 6 — File Integrity Monitoring (FIM) with Wazuh

I configured **real-time File Integrity Monitoring** on a monitored endpoint, then simulated an attacker tampering with a sensitive file — and showed Wazuh detecting the **creation, modification, and deletion** instantly, with the **exact changed content**, a **MITRE ATT&CK** classification, and **compliance** mappings.

> **Part of my Home SOC Lab** — a hands-on cybersecurity project building and defending a small security operations environment. Builds directly on Lab 5 (Wazuh SIEM).

---

## 🎯 What this project demonstrates
- **File Integrity Monitoring** — real-time detection of file create / modify / delete
- **SIEM configuration** — editing and tuning the Wazuh agent (`ossec.conf`)
- **Log-driven troubleshooting** — found and fixed a silent config error by reading agent logs *(see the highlight below — this is the part I'm most proud of)*
- **Alert investigation** — reading an alert's full detail: content diff, hashes, MITRE ATT&CK, compliance
- **Detection engineering mindset** — configure, trigger, verify

## 🧰 Tech stack
`Wazuh 4.14 (syscheck / FIM)` · `Linux (Ubuntu)` · `systemd` · `MITRE ATT&CK` · `NIST 800-53` · `PCI-DSS`

---

## 📸 Walkthrough

### 1. Enable real-time monitoring on the agent
Added a watched folder to the Wazuh agent config and confirmed in the agent log that it was armed in **real time**.
```xml
<directories check_all="yes" realtime="yes" report_changes="yes">/root/fim-test</directories>
```
Log confirmation: `Directory set for real time monitoring: '/root/fim-test'`.
*Skill: SIEM agent configuration.*
![realtime monitoring enabled](screenshots/01-realtime-monitoring-enabled.png)

### 2. Simulate an attacker tampering with a file
Created, modified, and deleted a fake credentials file — the kind of action an attacker takes when planting a backdoor account.
```bash
sudo touch  /root/fim-test/passwords.txt
echo "admin:123456" | sudo tee -a /root/fim-test/passwords.txt
sudo rm     /root/fim-test/passwords.txt
```
*Skill: safe offensive testing in an isolated lab.*
![simulate file tampering](screenshots/02-simulate-file-tampering.png)

### 3. Wazuh detects all three actions
Each action generated its own alert, in real time:

| Event | Rule description | Level | Rule ID |
|---|---|---|---|
| **added** | File added to the system | 5 | 554 |
| **modified** | Integrity checksum changed | 7 | 550 |
| **deleted** | File deleted | 7 | 553 |

*Skill: verifying detection coverage.*
![fim alerts detected](screenshots/03-fim-alerts-detected.png)

### 4. Investigate the alert — the evidence
Opening the "modified" alert reveals exactly what happened:

- **`syscheck.diff` → `> admin:123456`** — the *exact line the attacker added* to the file.
- **`rule.mitre` → T1565.001 · Stored Data Manipulation (tactic: Impact)** — auto-classified to MITRE ATT&CK.
- **`md5_before` vs `md5_after`** — the file's hash changed: mathematical proof of tampering.
- **`mode: realtime`** — caught instantly, not on a delayed scan.
- **`nist_800_53: SI.7` · `pci_dss: 11.5`** — mapped to compliance standards for audits.

*Skill: alert triage & evidence analysis.*
![alert detail: diff, MITRE, compliance](screenshots/04-alert-detail-diff-mitre-compliance.png)

---

## 🛠️ Real-world troubleshooting highlight
My first config was silently ignored — **no alerts appeared**. Instead of guessing, I read the agent log and found the root cause:
```
wazuh-syscheckd: WARNING: (1230): Invalid element in the configuration: 'directory'.
```
The agent had **rejected my `<directory>` (singular) tag and dropped the whole setting** — so the folder was never watched. The fix was the **plural** element, `<directories>`, which the log then confirmed was accepted (`Monitoring path: '/root/fim-test' ... realtime`).

**Takeaway:** config files fail silently — the log is the source of truth. Reading logs to find a one-word syntax error is exactly the day-to-day work of a SOC analyst.

---

## 🎯 Result
Real-time FIM is live on the endpoint. A single modification alert delivers **detection + exact change + MITRE classification + compliance mapping** — the full picture a SOC analyst needs to triage a file-tampering incident.

## 🚀 Next steps
Lab 7 — Vulnerability Detection with Wazuh · extending FIM to critical paths like `/etc` and `/bin`.

---
*Cybersecurity learning project · 2026*
