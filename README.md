# 🛡️ Cybersecurity Homelab & Penetration Testing Writeups

This repository documents the architecture, network isolation setup, and hands-on penetration testing writeups from my personal virtualized cybersecurity homelab. 

The primary goal of this project is to build a deep, foundational understanding of network protocols, vulnerability mechanics, and defensive remediation strategies rather than relying solely on automated tools.

---

## 🏗️ 1. Lab Network Architecture

To ensure strict containment and safety, all virtual machines run inside an isolated virtual network (`NatNetwork`) hosted on **Oracle VirtualBox**. This isolates vulnerable target machines from the host OS and external physical networks while allowing outbound internet access for tool updates.

```text
[ Host Machine ]
       │
       ▼ (Hypervisor: Oracle VirtualBox)
┌──────────────────────────────────────────────────────────┐
│               Isolated Virtual LAN (NatNetwork)          │
│                    Subnet: 10.0.2.0/24                   │
│                                                          │
│   ┌───────────────────────┐    ┌──────────────────────┐  │
│   │   Attacker Machine    │    │    Target Machine    │  │
│   │   OS: Kali Linux      │───▶│   OS: Metasploitable2│  │
│   │   IP: 10.0.2.x        │    │   IP: 10.0.2.3       │  │
│   └───────────────────────┘    └──────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

### Virtual Machine Inventory

| Role | VM Name | Operating System | Network Mode | IP Address | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Attacker** | Kali-Attacker | Kali Linux | `NatNetwork` | `10.0.2.x` *(Replace with your IP)* | Reconnaissance, scanning, exploitation, and packet analysis |
| **Target 01** | Metasploitable2 | Ubuntu Linux (Intentionally Vulnerable) | `NatNetwork` | `10.0.2.3` | Simulating a misconfigured and unpatched Linux server |

---

## 🌟 2. Featured Writeups & Labs

* **[01 - Metasploitable2: Enumeration & Port 1524 Bind Shell Exploitation](./writeups/01-metasploitable2-bindshell.md)**
  * *Key Concepts:* Nmap Service Fingerprinting (`-sV`), TCP Three-Way Handshake, Bind Shell Mechanics, Linux Process Privilege Inheritance, and Firewall Ingress Remediation.

---

## ⚠️ Disclaimer

All activities, scans, and exploitations documented in this repository were conducted strictly within a **locally hosted, isolated, and authorized lab environment** for educational and defensive research purposes.

