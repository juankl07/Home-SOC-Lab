# 🧱 Lab 4 — Host Firewall (UFW) + Scan Verification

Configured a **default-deny host firewall** with UFW, then verified it from an attacker's point of view with an `nmap` scan — proving only the intended port is reachable.

> **Part of my Home SOC Lab** — a hands-on cybersecurity project building and defending a small security operations environment.

---

## 🎯 Skills demonstrated
- Host firewall configuration (UFW / iptables)
- Default-deny security model
- Port scanning & verification (`nmap`)
- Blue-team / red-team mindset (configure, then test)

## 🧰 Tech
`Linux (Ubuntu)` · `UFW` · `nmap`

---

## 📸 Walkthrough

**Step 1 — Allow SSH first**
Allowed port 22 **before** enabling the firewall — avoiding locking myself out.
*Skill: safe firewall rollout.*
![allow ssh](screenshots/01-allow-ssh-first.png)

**Step 2 — Default-deny policy**
Set the firewall to **deny all incoming** and allow outgoing by default — only explicitly allowed traffic gets in.
*Skill: default-deny security model.*
![default deny](screenshots/02-default-deny-incoming.png)

**Step 3 — Review the firewall status**
Confirmed the active rules with `ufw status verbose`.
*Skill: verifying security controls.*
![firewall status](screenshots/03-firewall-status.png)

**Step 4 — Verify with an nmap scan**
Scanned the host as an attacker would: **only port 22 is open**, everything else is filtered — the firewall works.
*Skill: port scanning & external verification.*
![nmap scan](screenshots/04-nmap-scan-verification.png)

---

## 🎯 Result
The host now blocks all inbound traffic except SSH, confirmed by an independent `nmap` scan — a minimal, verifiable attack surface.

## 🧠 Why it matters
A default-deny firewall is a core defensive control. Verifying it with a scan (not just trusting the config) is exactly how security teams validate their defenses.

---
*Cybersecurity learning project · 2026*
