# 🔑 Lab 1 — SSH Key Authentication

Replaced password-based SSH login with **public-key authentication** — the industry-standard way to log into Linux servers securely and without typing a password.

> **Part of my Home SOC Lab** — a hands-on cybersecurity project building and defending a small security operations environment.

---

## 🎯 Skills demonstrated
- Linux server administration (SSH)
- Public-key cryptography (key pairs, `ed25519`)
- Secure remote access configuration

## 🧰 Tech
`Linux (Ubuntu)` · `OpenSSH` · `ssh-keygen` · `ssh-copy-id`

---

## 📸 Walkthrough

**Step 1 — Generate an SSH key pair**
Created a modern `ed25519` key pair (a private key that stays on my machine + a public key to share).
*Skill: public-key cryptography.*
![generate key pair](screenshots/01-generate-ssh-keypair.png)

**Step 2 — Copy the public key to the server**
Installed the public key on the server so it recognizes my machine.
*Skill: secure access provisioning.*
![copy public key](screenshots/02-copy-public-key-to-server.png)

**Step 3 — Passwordless login**
Logged in with the key — no password needed, and far harder to brute-force.
*Skill: secure remote access.*
![passwordless login](screenshots/03-passwordless-login.png)

---

## 🎯 Result
SSH now authenticates with a cryptographic key instead of a password — stronger security and a foundation for the hardening done in **Lab 2**.

## 🧠 Why it matters
Passwords can be guessed or brute-forced; SSH keys practically can't. Key-based auth is a baseline security control on virtually every production Linux server.

---
*Cybersecurity learning project · 2026*
