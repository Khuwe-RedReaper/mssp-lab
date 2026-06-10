<div align="center">

```
╔══════════════════════════════════════════════════════════════╗
║              MSSP SECURITY LAB — DOCUMENTATION               ║
║                                                              ║
║   STATUS : [ ACTIVE BUILD ]          CLEARANCE : PUBLIC      ║
║   TYPE   : MSSP Security Lab                                 ║
║   UPDATED: May 2026                                          ║
╚══════════════════════════════════════════════════════════════╝
```

![Status](https://img.shields.io/badge/STATUS-ACTIVE%20BUILD-00ff41?style=for-the-badge&labelColor=000000)
![Hypervisor](https://img.shields.io/badge/HYPERVISOR-PROXMOX-E57000?style=for-the-badge&labelColor=000000)
![SIEM](https://img.shields.io/badge/SIEM-WAZUH-00aaff?style=for-the-badge&labelColor=000000)
![Firewall](https://img.shields.io/badge/FIREWALL-FORTIGATE%2060F-EE3124?style=for-the-badge&labelColor=000000)

</div>

---

```
root@khuwe:~$ cat lab_overview.txt
```

A security lab environment built to simulate MSSP operations.
Covers Active Directory attack & defend, SIEM detection engineering,
network segmentation, and penetration testing workflows.

---

## `>> DEPLOYED STACK`

```
┌─────────────────────────────────────────────────────────────┐
│  LAYER              TECHNOLOGY              STATUS           │
├─────────────────────────────────────────────────────────────┤
│  Hypervisor         Proxmox VE              ✔ Operational    │
│  Firewall           FortiGate 60F           ⚠ Pending NFR   │
│  Switching          HP ProCurve 1810G-24    ⚠ VLAN Pending  │
│  Internet           Starlink                ✔ Active         │
│  Remote Access      Tailscale VPN           ✔ Active         │
│  SIEM / XDR         Wazuh                   ✔ Operational    │
│  Domain Controller  Windows Server 2022     ✔ Operational    │
│  Endpoints          Windows 11 Ent + Std    ✔ Deployed       │
│  Attack Platform    Kali Linux              ✔ Deployed       │
│  Web Server         Ubuntu 22.04 LTS        ⚠ In Progress   │
└─────────────────────────────────────────────────────────────┘
```

---

## `>> VIRTUAL MACHINES`

```
┌──────────────────────────────────────────────────────────────┐
│  VM ROLE                    OS                    STATUS      │
├──────────────────────────────────────────────────────────────┤
│  Domain Controller / AD     Windows Server 2022   ✔ Online   │
│  Endpoint 01                Win 11 Enterprise     ✔ Online   │
│  Endpoint 02                Win 11 (Standalone)   ✔ Online   │
│  SIEM — Wazuh               Ubuntu 22.04 LTS      ✔ Online   │
│  Pentest VM                 Kali Linux            ✔ Online   │
│  Web Server (DMZ Target)    Ubuntu 22.04 LTS      ⚠ Build   │
└──────────────────────────────────────────────────────────────┘
```

---

## `>> NETWORK TOPOLOGY`

```
                        [ INTERNET ]
                             |
                      [ Starlink ] ✔
                             |
               [ FortiGate 60F Firewall ] ⚠ Pending
               Inter-VLAN routing · WAN gateway
               Firewall policy enforcement
                             |
          [ HP ProCurve 1810G-24 Switch ] ⚠ Pending
               VLAN trunk to Proxmox host
                             |
              ┌──────────────────────────┐
              │   PROXMOX HYPERVISOR     │
              └──────────────────────────┘
                    |          |
         ┌──────────┘          └──────────┐
         |                               |
   ┌─────────────┐               ┌───────────────┐
   │  AD / DC    │               │  Wazuh SIEM   │
   │  Win 11 Ent │               │  Kali Linux   │
   │  Win 11 Std │               │  Web Server   │
   └─────────────┘               └───────────────┘
```

---

## `>> VLAN SEGMENTATION`

```
┌──────────────────────────────────────────────────────────────┐
│  VLAN ID   NAME                 PURPOSE                       │
├──────────────────────────────────────────────────────────────┤
│  VLAN 10   Management           Infrastructure mgmt traffic   │
│  VLAN 20   Servers / Core       Domain controller, services   │
│  VLAN 30   User Endpoints       Workstations, endpoint VMs    │
│  VLAN 40   Security Tools       Wazuh SIEM · Kali · tooling   │
│  VLAN 50   DMZ / Test Zone      Web server · exposed targets  │
│  VLAN 60   Guest / Test         Isolated non-domain targets   │
└──────────────────────────────────────────────────────────────┘

  ⚠  VLAN config pending FortiGate NFR license approval
```

---

## `>> ATTACK / DETECT PIPELINE`

```
root@khuwe:~$ cat attack_detect_flow.txt

  ┌─────────────┐     simulated attacks      ┌──────────────────┐
  │  Kali Linux │ ─────────────────────────▶ │  Lab Endpoints   │
  │  [ VLAN 40 ]│   enumeration              │  AD · Win11 · Web│
  └─────────────┘   exploitation             └────────┬─────────┘
                    lateral movement                  │
                                               events │ logged
                                                      ▼
                                          ┌───────────────────────┐
                                          │     Wazuh SIEM / XDR  │
                                          │  alert · triage · IR  │
                                          └───────────────────────┘

  Planned: NodeZero autonomous pentesting  →  cross-VLAN attack paths
  Planned: Securden PAM                   →  privileged access control
```

**NodeZero VLAN Access Policy (planned):**

| Source | Target | Access |
|--------|--------|--------|
| VLAN 40 — Security Tools | VLAN 20 — Servers | ✔ Permitted |
| VLAN 40 — Security Tools | VLAN 30 — Endpoints | ✔ Permitted |
| VLAN 40 — Security Tools | VLAN 50 — DMZ | ✔ Permitted |
| VLAN 40 — Security Tools | VLAN 10 — Management | ✘ Denied |

---

## `>> BUILD PROGRESS`

```
  Proxmox Hypervisor Installation  ████████████████████  ✔ Complete
  Starlink Internet                ████████████████████  ✔ Active
  Tailscale VPN                    ████████████████████  ✔ Active
  Active Directory / Domain        ████████████████████  ✔ Complete
  Wazuh SIEM Deployment            ████████████████████  ✔ Operational
  Kali Linux Pentest VM            ████████████████████  ✔ Deployed
  Web Server (DMZ Target)          ██████████░░░░░░░░░░  ⚠ In Progress
  FortiGate 60F Configuration      ░░░░░░░░░░░░░░░░░░░░  ✗ Pending
  VLAN Segmentation                ░░░░░░░░░░░░░░░░░░░░  ✗ Pending
  Host RAM Upgrade                 ░░░░░░░░░░░░░░░░░░░░  ✗ Required
```

---

## `>> ROADMAP`

```
root@khuwe:~$ cat roadmap.txt
```

- [ ] Obtain FortiGate NFR license → configure WAN, interfaces & firewall policies
- [ ] Implement VLAN segmentation — trunk ports, inter-VLAN routing, zone isolation
- [ ] Host RAM upgrade — expand capacity for additional VMs and headroom
- [ ] Enrol all VMs as Wazuh agents — full endpoint visibility
- [ ] Complete web server build → move into VLAN 50 DMZ as pentest target
- [ ] Deploy NodeZero — autonomous attack simulation across lab zones
- [ ] Deploy Securden PAM — privileged access management testing
- [ ] Snapshot all VMs pre-testing — Proxmox rollback capability

---

## `>> BUILD PHASES`

```
  Phase 1 — Foundation     ████████████████████  ✔ COMPLETE
  ├── Proxmox, Starlink, AD, Wazuh, Kali all operational

  Phase 2 — Perimeter      ██████░░░░░░░░░░░░░░  IN PROGRESS
  └── FortiGate 60F config pending NFR license

  Phase 3 — Segmentation   ░░░░░░░░░░░░░░░░░░░░  PLANNED
  └── VLAN implementation across all lab zones

  Phase 4 — Capacity       ░░░░░░░░░░░░░░░░░░░░  REQUIRED
  └── RAM upgrade for additional VM headroom

  Phase 5 — Service Ready  ░░░░░░░░░░░░░░░░░░░░  PLANNED
  └── Web server · NodeZero · Securden · demo scenarios
```

---

## `>> SCOPE & DISCLAIMER`

```
┌──────────────────────────────────────────────────────────────┐
│  ⚠  AUTHORISED USE ONLY                                      │
│                                                              │
│  All penetration testing and attack simulation conducted     │
│  within this lab is strictly isolated to the internal lab    │
│  environment. No activity targets external systems or        │
│  production infrastructure.                                  │
└──────────────────────────────────────────────────────────────┘
```

---

<div align="center">

```
root@khuwe:~$ whoami
```

**ONALETHATA LESLEY KHUWE**
Cybersecurity Engineer · Red Team Operator · Gaborone, Botswana 🇧🇼

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=000000)](https://linkedin.com/in/onalethata-lesley-khuwe-203614223)
[![GitHub](https://img.shields.io/badge/GitHub-Khuwe--RedReaper-00ff41?style=for-the-badge&logo=github&logoColor=white&labelColor=000000)](https://github.com/Khuwe-RedReaper)

```
root@khuwe:~$ _
```

</div>
