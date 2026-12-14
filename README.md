# 🛡️ SOC Homelab – Proxmox, Wazuh & Suricata

![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-005571)
![Suricata](https://img.shields.io/badge/Suricata-IDS-EF4444)
![Linux](https://img.shields.io/badge/Linux-Debian-FCC624?logo=linux&logoColor=black)

## 📌 Project Overview

This project focuses on building a personal Security Operations Center (SOC) homelab using open-source technologies to simulate, detect, monitor and investigate security events in a controlled environment.

## 🎯 Objectives

- Build a virtualized IT infrastructure.
- Deploy a centralized SIEM solution.
- Monitor network traffic using an IDS.
- Detect suspicious SSH authentication attempts.
- Monitor file integrity in real time.
- Develop custom network detection rules.
- Investigate alerts using MITRE ATT&CK.

## 🛠️ Technologies

| Technology | Purpose |
|---|---|
| Proxmox VE | Virtualization infrastructure |
| LXC | Linux containers |
| Wazuh | SIEM and endpoint monitoring |
| Suricata | Network intrusion detection |
| Tailscale | Secure connectivity |
| Nmap | Network reconnaissance testing |
| Debian / Ubuntu | Linux operating systems |
| UTM / VMware Fusion | Virtualization environments |



## 🗺️ SOC Architecture

```mermaid
flowchart TD
    A["MacBook Pro - Nmap / SSH"] --> B["Proxmox VE"]
    B --> C["LXC Containers"]
    B --> D["Suricata IDS"]
    D -->|eve.json| E["Wazuh Agent"]
    F["SSH Logs & FIM"] --> E
    E -->|Tailscale VPN| G["Wazuh Manager"]
    G --> H["Wazuh Indexer"]
    H --> I["Wazuh Dashboard"]

    classDef orange fill:#e57000,color:#fff,stroke:#e57000
    classDef blue fill:#005571,color:#fff,stroke:#38bdf8
    classDef red fill:#b91c1c,color:#fff,stroke:#ef4444
    class B orange
    class D red
    class E,G,H,I blue
```




## 🏗️ Infrastructure

The homelab includes 12 LXC resources, including one template, with services such as DNS, Apache, LDAP, Samba, NFS, Proxy and Certificate Authority.

Suricata monitors network traffic on the Proxmox bridge interface. Security events are collected by the Wazuh agent and forwarded to the Wazuh server through Tailscale.

## 🔍 Detection Scenarios

| Scenario | Detection | Status |
|---|---|---|
| SSH authentication failures | Wazuh | ✅ Validated |
| File integrity modification | Wazuh FIM | ✅ Validated |
| TCP port scanning | Suricata custom rule | ✅ Validated |
| Centralized IDS alerts | Wazuh SIEM | ✅ Validated |

## 🧠 MITRE ATT&CK

- T1110.001 — Password Guessing
- T1021.004 — SSH
- T1565.001 — Stored Data Manipulation
- T1046 — Network Service Discovery (port scan scenario)

## 📊 Results

- 53,728 Suricata detection rules successfully loaded.
- Custom TCP port scan detection signature.
- Real-time file integrity monitoring.
- Centralized security alert collection.
- Successful detection of controlled security simulations.

## 🔐 Security and Ethics

All security tests were conducted exclusively within my personal, authorized lab environment.

Suricata operates in IDS mode, providing detection rather than active traffic blocking. Sensitive infrastructure information is anonymized before publication.

## 👨‍💻 Author

**Ismail Daali**

Cybersecurity Student | SOC | SIEM | Network Security | Linux

## 🚀 Future Improvements

- Advanced alert correlation.
- Network segmentation and hardening.
- Automated incident response.
- Infrastructure performance monitoring.
- Additional attack detection scenarios.
