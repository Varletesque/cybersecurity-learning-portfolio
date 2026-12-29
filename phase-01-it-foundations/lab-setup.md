
# Lab Setup (Lesson 0)

**Student:** Ashlee Venisse R. Fundal
**Date:** [today's date]
**Hypervisor:** VMware Workstation Pro
**Host OS:** Windows 11 Home Single Language
**Host Hardware:** 24GB RAM, AMD Ryzen 7 7435HS, NVIDIA RTX 2050 (4GB)

---

## 1. Lab Purpose

This lab provides an isolated environment for legal security practice.
All virtual machines are connected to a Host-only network so they can
communicate with each other but are isolated from the internet and my
home network.

---

## 2. Virtual Machine Specifications

| VM Name | OS | Role | RAM | IP Address | Network Mode |
|---|---|---|---|---|---|
| Kali-Linux | Kali Linux | Attacker | [e.g., 4096 MB] | 192.168.85.128 | Host-only |
| Metasploitable | Ubuntu 8.04 (Metasploitable 2) | Vulnerable target | 1024 MB | 192.168.85.129 | Host-only |

---

## 3. Network Diagram (Text Description)

[Windows 11 Host]
       |
[VMware Host-only Network: 192.168.85.0/24]
       |
       +-- Kali Linux (192.168.85.128) — attacker machine
       |
       +-- Metasploitable 2 (192.168.85.129) — target machine
             - DVWA web app: http://192.168.85.129/dvwa

Isolation rules:
- No VM uses NAT or Bridged mode.
- No VM is exposed to the internet or home network.
- Targets are only reachable from the Host-only network.

---

## 4. Credentials Used (Lab Only)

| VM | Username | Password |
|---|---|---|
| Metasploitable 2 | msfadmin | msfadmin |
| DVWA | admin | password |

Note: These are default lab credentials and are not used anywhere else.

---

## 5. Verification Steps and Results

| Check | Command / Action | Result |
|---|---|---|
| Metasploitable boots | Start VM | Login prompt reached |
| Metasploitable IP | `ifconfig` | 192.168.85.129 |
| Kali IP | `ip a` | 192.168.85.128 |
| Ping from Kali | `ping -c 3 192.168.85.129` | [PASS/FAIL] |
| DVWA reachable | Browser → `http://192.168.85.129/dvwa` | [PASS/FAIL] |
| Snapshot taken | VM → Snapshot → `clean-install` | [PASS/FAIL] |

---

## 6. Screenshot List

Store screenshots in `phase-01-it-foundations/screenshots/`:

1. `01-metasploitable-login.png` — Metasploitable login prompt
2. `02-metasploitable-ifconfig-1.png`,`02-metasploitable-ifconfig-2.png` — `ifconfig` output showing 192.168.85.129
3. `03-kali-ip-a.png` — `ip a` output showing 192.168.85.128
4. `04-ping-success.png` — Kali pinging Metasploitable successfully
5. `05-dvwa-login.png` — DVWA login page in Kali browser
6. `06-snapshot.png` — VMware snapshot named `clean-install`

---

## 7. Fixes Applied During Setup

- Removed the unused CD/DVD device (`sata0:1`) to stop a VMware
  warning about a missing host device.
- Changed both VMs to Host-only networking so they share
  `192.168.85.0/24`.

---

## 8. Safety and Ethics

- All targets are owned by me and run locally in isolated VMs.
- I will not test any system I do not own or have written permission to test.
- I will not expose Metasploitable 2 to the internet or untrusted networks.
- I will not publish live credentials for real systems.
