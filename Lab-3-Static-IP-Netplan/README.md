# 🌐 Lab 3 — Static IP with netplan

Gave the server a **fixed IP address** using Ubuntu's `netplan` — so it always lives at a known, predictable address (essential for servers, firewalls, and monitoring).

> **Part of my Home SOC Lab** — a hands-on cybersecurity project building and defending a small security operations environment.

---

## 🎯 Skills demonstrated
- Linux network configuration (`netplan`)
- Backup-before-change discipline
- Connectivity troubleshooting

## 🧰 Tech
`Linux (Ubuntu)` · `netplan` · `YAML` · `ping`

---

## 📸 Walkthrough

**Step 1 — Back up the current config**
Saved a copy of the netplan file first, so any mistake is reversible.
*Skill: safe change management.*
![backup config](screenshots/01-backup-netplan-config.png)

**Step 2 — Configure the static IP**
Set a fixed address (`192.168.1.110`), gateway, and DNS in the netplan YAML.
*Skill: Linux network configuration.*
![static IP config](screenshots/02-static-ip-configuration.png)

**Step 3 — Apply the changes**
Applied the new network settings with `netplan apply`.
*Skill: applying infrastructure config.*
![apply netplan](screenshots/03-apply-netplan.png)

**Step 4 — Verify connectivity**
Confirmed the server is reachable at its new fixed address with `ping`.
*Skill: network troubleshooting.*
![connectivity test](screenshots/04-connectivity-test.png)

---

## 🎯 Result
The server now keeps the same IP across reboots — a requirement for hosting services, writing firewall rules, and connecting monitoring agents (as done in **Lab 5**).

## 🧠 Why it matters
Servers and security tools need stable addresses. A changing (DHCP) IP would break firewall rules, SSH configs, and agent-to-server connections.

---
*Cybersecurity learning project · 2026*
