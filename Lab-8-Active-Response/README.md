# 🛡️ Lab 8 — Active Response (Automated Attack Blocking with Wazuh)

I configured Wazuh **Active Response** so the SIEM doesn't just *detect* an attack — it **responds on its own**. When a brute-force attack hits SSH, Wazuh automatically **blocks the attacker's IP** with a host firewall rule, then **lifts the block** after a timeout. No human needed in the loop.

> **Part of my Home SOC Lab** — a hands-on cybersecurity project building and defending a small security operations environment. Builds on Lab 5 (Wazuh SIEM) and Lab 4 (host firewall).

---

## 🎯 What this project demonstrates
- **Detection + Response** — the core of what a SOC does, automated end to end
- **Active Response / SOAR mindset** — turning an alert into an automatic action
- **Attack simulation** — generating a real SSH brute-force to test the control
- **Alert correlation** — understanding how Wazuh groups many failures into one "brute force" verdict
- **Incident evidence** — reading the full event record (source IP, attacker username, raw log)
- **Safe automation** — using a timeout so a block is temporary and self-recovering

## 🧰 Tech stack
`Wazuh 4.14 (Active Response)` · `firewall-drop` / `iptables` · `Linux (Ubuntu)` · `OpenSSH` · `MITRE ATT&CK`

---

## ⚙️ How it works
A small `<active-response>` block was added to the Wazuh manager's `ossec.conf`:

```xml
<active-response>
  <command>firewall-drop</command>   <!-- WHAT: block the IP with a firewall rule -->
  <location>local</location>         <!-- WHERE: run on the agent that saw the attack -->
  <rules_id>5712</rules_id>          <!-- WHEN:  on rule 5712 (SSH brute force) -->
  <timeout>180</timeout>             <!-- HOW LONG: block for 180s, then auto-unblock -->
</active-response>
```

---

## 📸 Walkthrough

### 1. The Active Response rule
The `<active-response>` block configured in the Wazuh manager, tying the `firewall-drop` command to the SSH brute-force rule (5712) with a 180-second timeout.
*Skill: configuring automated response in a SIEM.*
![active response config](screenshots/01-active-response-config.png)

### 2. Wazuh manager running with the new config
The service restarts cleanly and loads the new configuration (`active (running)`, `status=0/SUCCESS`). `wazuh-execd` — the component that runs active responses — is live.
*Skill: service management & safe config changes (backup → edit → verify → restart).*
![wazuh manager running](screenshots/02-wazuh-manager-running.png)

### 3. The attack — and the automatic block
A simulated brute-force from the attacker machine fires repeated SSH logins. The output tells the whole story:
- **`Permission denied`** → attempts reach the server and fail (door open, login rejected)
- **`Connection closed`** → the exact moment Wazuh applied the block, mid-connection
- **`Connection timed out`** → the attacker can no longer even reach port 22 — **blocked**

*Skill: attack simulation & verifying a control from the attacker's point of view.*
![brute force attack blocked](screenshots/03-brute-force-attack-blocked.png)

### 4. The full cycle in the dashboard: Detect → Respond → Recover
Every stage is logged, end to end:

| rule.id | Event | Meaning |
|---|---|---|
| `5710` | Attempt to login using a non-existent user | each individual failed attempt |
| `5712` | **sshd: brute force trying to get access** (level 10) | the **detection** — the pattern is recognized |
| `651` | **Host Blocked by firewall-drop Active Response** | the **response** — attacker auto-blocked |
| `652` | **Host Unblocked by firewall-drop Active Response** | **auto-recovery** after the timeout |

The block (`651`) fired at `20:52:33` and the unblock (`652`) at `20:55:36` — exactly the **180-second** timeout, confirmed in production.
*Skill: reading the detect-respond-recover lifecycle in a SIEM.*
![dashboard detect respond recover](screenshots/04-dashboard-detect-respond-recover.png)

### 5. The incident detail — who, what, how
Expanding the block event shows everything an analyst needs:
- **`srcip` 192.168.1.105** — the attacker's address
- **`srcuser` hacker** — the username that was being brute-forced
- **`full_log`** — the raw evidence: `Invalid user hacker from 192.168.1.105 port 36050`
- **`rule.frequency` 8** — it took **8 failures** to trigger the brute-force rule (correlation threshold)

*Skill: incident investigation — identifying source, method, and the system's response.*
![alert detail source ip](screenshots/05-alert-detail-srcip.png)

---

## 🧠 Key concepts (what I can explain in an interview)
- **Active Response** = a SIEM reacting automatically to an alert (block an IP, kill a process, isolate a host). The entry-level idea behind **SOAR** (Security Orchestration, Automation & Response).
- **Rule 5712** = Wazuh correlates multiple failed logins (rule 5710) from one source; after **8** within a window it declares *brute force*.
- **`firewall-drop`** = a built-in Wazuh command that adds a firewall (`iptables`) DROP rule for the attacker's IP.
- **Why a timeout** = a temporary block stops the attack without permanently locking out an address (which could be shared, or your own) — automation with a safety net.
- **`location: local`** = the response runs on the agent that observed the attack, blocking the attacker right at the targeted host.

## 🎯 Result
A SOC that **detects *and* responds** — the full defensive loop, automated. The attack is stopped within seconds of being recognized, every stage is logged for investigation, and the block clears itself safely. This is the capability that turns a monitoring setup into an actual defense.

## 🚀 Next steps
Cloud SIEM — Microsoft Sentinel on Azure · Python log-analysis tooling.

---
*Cybersecurity learning project · 2026*
