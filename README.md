# Splunk SIEM Home Lab (Undergoing 🚀)

A hands-on, enterprise-grade SIEM home lab setup to simulate real-world cyber attacks, centralized log management, network intrusion detection, and SOC monitoring.

## 📌 Project Overview
This project focuses on building an isolated corporate network environment to practice threat hunting and security telemetry. By integrating a centralized SIEM platform with firewalls, network IDS, and endpoint log forwarders, the lab mirrors a fully functioning Security Operations Center (SOC).

## 🛠️ Current Progress (Under Construction)
- [x] **Network Architecture Design:** Planned network segmentation for SIEM, DMZ, Enterprise Apps, and Attacker zones.
- [x] **Splunk Core Setup:** Deployed Splunk Enterprise on Ubuntu Server 22.04 LTS and configured global web access.
- [ ] **Firewall & IDS Integration:** Configuring pfSense firewall and Suricata IDS to route traffic and forward network alerts (Syslog/UDP 514).
- [ ] **Endpoint Telemetry:** Deploying Splunk Universal Forwarders on Windows Server and Linux nodes (TCP 9997).
- [ ] **Attack Simulation:** Setting up Kali Linux to test and detect brute-force, web exploits, and recon activities on Splunk dashboards.

---
*Note: This repository is actively updated as the lab components are being deployed step-by-step.*
