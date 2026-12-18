# 🛡️ Home SOC Lab — Wazuh SIEM: Deployment & Threat Detection

I built a small **Security Operations Center (SOC)** in a home lab: deployed the **Wazuh SIEM**, enrolled a monitoring **agent** on a victim machine, simulated a **brute-force attack**, and showed Wazuh **detecting and classifying** it with **MITRE ATT&CK** — the core daily workflow of a junior SOC analyst.

---

## 🎯 What this project demonstrates
- **Linux server administration** — Ubuntu Server, `systemd` services, `netplan`, package install (`apt`/`dpkg`).
- **Virtualized network design** — isolated private network between VMs (VirtualBox Internal Network), static IP addressing, connectivity troubleshooting.
- **SIEM deployment** — installed and operated **Wazuh 4.14** (indexer + server + dashboard).
- **Endpoint monitoring** — enrolled and connected a Wazuh agent to the manager.
- **Threat detection & analysis** — simulated an attack, read the alerts, interpreted rule levels, and mapped the activity to **MITRE ATT&CK**.
- **Security hygiene** — SSH key authentication, credentials kept out of the repo.

---

## 🧰 Tech stack
`VirtualBox` · `Ubuntu Server` · `Wazuh 4.14 (SIEM)` · `SSH` · `netplan` · `systemd` · `MITRE ATT&CK`

## 🗺️ Lab architecture
```
Laptop ──SSH 2222 / Dashboard 8443──► wazuh-server  (SIEM: indexer + server + dashboard)
                                           │  "intnet"  private network
                                           ▼  192.168.56.10  ◄── events 1514/1515 ──  192.168.56.11
                                        victim-server  (Wazuh agent)
```
- **wazuh-server** = the monitoring brain (the "security camera control room").
- **victim-server** = the monitored machine running the agent (the "camera").
- **intnet** = a private network so the agent can reach the manager securely.

---

## 📸 Step-by-step walkthrough
> Each screenshot below shows a real step from the lab, with what it is and the skill it proves.

### 🔌 Phase 1 — Private network between the VMs

**Screenshot 2 — VirtualBox Internal Network (`intnet`)**
Added a second network card to each VM on a private, isolated network so the two VMs can talk without exposing traffic to the internet.
*Skill: virtualized network design.*
![VirtualBox Internal Network](screenshots/02-virtualbox-internal-network.png)

**Screenshots 3 & 4 — Static IPs via netplan**
Assigned fixed addresses (`192.168.56.10` for the SIEM, `192.168.56.11` for the victim) so the agent always finds the manager.
*Skill: Linux network configuration.*
![wazuh static IP](screenshots/03-wazuh-server-static-ip.png)
![victim static IP](screenshots/04-victim-server-static-ip.png)

**Screenshot 5 — Connectivity test (`ping`)**
`0% packet loss` confirms the two VMs communicate over the private network.
*Skill: network troubleshooting.*
![ping success](screenshots/05-connectivity-test-ping.png)

### 🛡️ Phase 2 — Install the Wazuh SIEM

**Screenshot 6 — Wazuh installation finished**
One-command all-in-one install of the indexer, server and dashboard. *(Admin password redacted for security.)*
*Skill: SIEM deployment.*
![install finished](screenshots/06-wazuh-installation-finished.png)

**Screenshot 1 — Wazuh dashboard (no agents yet)**
The Wazuh web console right after install — the next task is to enroll an endpoint.
*Skill: operating a SIEM console.*
![dashboard no agents](screenshots/01-wazuh-dashboard-no-agents.png)

### 🕵️ Phase 3 — Deploy & connect the agent

**Screenshots 7 & 8 — Deploy-agent wizard + install command**
Used the dashboard wizard to generate the exact agent install command, pointing the agent to the manager at `192.168.56.10`.
*Skill: endpoint onboarding.*
![deploy wizard](screenshots/07-deploy-agent-wizard.png)
![install command](screenshots/08-agent-install-command.png)

**Screenshots 9 & 10 — Agent installed and running**
Installed the agent package and confirmed the service is `active (running)` with `systemctl`.
*Skill: Linux service management (systemd).*
![agent installed](screenshots/09-agent-package-installed.png)
![agent active](screenshots/10-agent-service-active.png)

**Screenshot 11 — Agent connected to the SIEM**
`victim-server` appears in the dashboard with status **active** — monitoring is live.
*Skill: verifying endpoint telemetry.*
![agent connected](screenshots/11-agent-connected-dashboard.png)

### 🚨 Phase 4 — Attack simulation & detection

**Screenshot 12 — SSH brute-force simulation**
Launched 10 failed SSH login attempts from the "attacker" (the laptop) against the victim — a classic brute-force pattern.
*Skill: safe offensive testing in an isolated lab.*
![brute force](screenshots/12-ssh-bruteforce-simulation.png)

**Screenshot 13 — MITRE ATT&CK detection**
Wazuh automatically mapped the activity to **Brute Force**, **Password Guessing** and **SSH** techniques.
*Skill: threat classification with MITRE ATT&CK.*
![mitre detection](screenshots/13-mitre-attack-detection.png)

**Screenshot 14 — Alerts generated**
The individual alerts: rule **5710** (non-existent user, level 5) and the correlated rule **5712** (brute force, **level 10**).
*Skill: alert triage & log analysis.*
![alerts](screenshots/14-bruteforce-alerts-detected.png)

---

## 🎯 Result
Wazuh detected the attack and raised a **level-10 (high) alert (rule 5712)** by correlating many failed logins, auto-classifying it under **MITRE ATT&CK: Brute Force** — exactly how a SIEM surfaces real threats to an analyst.

| Rule | Level | Meaning |
|---|---|---|
| 5710 | 5 🟡 | Login attempt with a non-existent user |
| **5712** | **10 🔴** | **Brute force detected** |
| 5715 | 3 🟢 | Legitimate successful login |

## 🚀 Next steps
File Integrity Monitoring (FIM) · Vulnerability detection · Additional attack techniques (web, privilege escalation).

---
*Cybersecurity learning project · 2026*
