# 🛡️ Cybersecurity Home Lab - Internal Penetration Testing, VLAN Network Segmentation, pfSense Module Playground. 🛡️

## Overview
This repo documents a virtualized security lab that demonstrates network segmentation, firewalling, and offensive testing workflows in a controlled environment.

**Core pieces**
- **pfSense** — firewall/router, DNS, VPN gateway  
- **OpenVPN** — remote access into the lab from outside the LAN  
- **Kali Linux** — attacker VM for recon and exploitation  
- **OWASP Juice Shop** — intentionally vulnerable web app target  
- **Security VLAN** — isolates targets and simulates realistic network segmentation

## Objectives
- Design and implement VLAN-based segmentation using pfSense
- Design VLAN so internet access is routed through pfSense only 
- Configure firewall rules to restrict/allow traffic between VLANs  
- Use Kali to perform recon and exploit Juice Shop as a target  
- Enable secure remote access (OpenVPN) to access the lab from outside the home network  
- Capture artifacts (screenshots, configs, scans) and provide remediation notes

## Network Design
| Component | Purpose |
|---|---|
| pfSense (VM) | Routing, firewall rules, DNS, VPN server |
| Security VLAN | Isolated subnet for vulnerable targets |
| Kali VM | Offensive tooling: I mean...It's Kali!  NMap, BurpSuite, Metasploit, etc. |
| Juice Shop VM | Target application for exploit practice |
| Remote OpenVPN | Secure remote connectivity to lab from outside network |

## OpenVPN (Remote Access)
- pfSense hosts an OpenVPN server; clients connect from Windows/Kali/phone.
- Access is restricted by firewall rules and client certificate authentication.

## Tools & Technologies
- pfSense (FreeBSD-based firewall/router)  
- OpenVPN (site/client VPN)  
- Kali Linux (offensive toolkit)  
- OWASP Juice Shop (vulnerable web app)  
- Virtualization: VMware (VM snapshots used for reproducibility)

## Demo & Artifacts (Planned)
- Even MORE Vulnerable VM for practice and pentesting
- IDS/IPS & SIEM implementation for monitoring and familiarity
- VLAN configuration screenshots (pfSense GUI)  
- OpenVPN server + example client config (sanitized)  
- Nmap/Gobuster scan outputs (sanitized)  
- Exploitation walkthrough (Juice Shop admin access)  
- Hardening recommendations

## Status
🚧 Work in progress — more screenshots, sanitized configs, and writeups to follow.
