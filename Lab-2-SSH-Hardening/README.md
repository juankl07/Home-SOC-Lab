# 🛡️ Lab 2 — SSH Hardening

Locked down the SSH service so it **only accepts key-based logins** — disabling password authentication and root login to shrink the attack surface.

> **Part of my Home SOC Lab** — a hands-on cybersecurity project building and defending a small security operations environment.

---

## 🎯 Skills demonstrated
- SSH service hardening
- Attack-surface reduction
- Safe config change workflow (validate before restart)

## 🧰 Tech
`Linux (Ubuntu)` · `OpenSSH` · `sshd_config` · `systemctl`

---

## 📸 Walkthrough

**Step 1 — Write the hardening config**
Created `/etc/ssh/sshd_config.d/00-hardening.conf` with: `PasswordAuthentication no`, `PubkeyAuthentication yes`, `PermitRootLogin no`.
*Skill: secure service configuration.*
![hardening config](screenshots/01-hardening-config.png)

**Step 2 — Validate and restart**
Checked the config with `sshd -t` (no typos = no lockout risk) before restarting the service.
*Skill: safe change management.*
![validate and restart](screenshots/02-validate-and-restart-sshd.png)

**Step 3 — Password login is now blocked**
Tested as an "attacker": a password login attempt is rejected with `Permission denied (publickey)` — only my key works.
*Skill: verifying a security control.*
![password login blocked](screenshots/03-password-login-blocked.png)

---

## 🎯 Result
The server now refuses password logins and root logins over SSH — only the authorized key is accepted. This closes off the most common SSH brute-force path (the exact attack later detected in **Lab 5**).

## 🧠 Why it matters
Most real-world SSH compromises come from password brute-forcing and exposed root login. Disabling both is a top hardening recommendation (CIS Benchmarks, NIST).

---
*Cybersecurity learning project · 2026*
