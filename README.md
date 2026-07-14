# Enterprise SOC Lab


![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Ubuntu%20%7C%20Windows-blue)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-005571)
![IDS](https://img.shields.io/badge/IDS-Suricata-orange)
![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED)
![License](https://img.shields.io/badge/License-See%20LICENSE-lightgrey)

Enterprise SOC Lab is a self-hosted Security Operations Center (SOC) built using Wazuh SIEM, Suricata IDS, Sysmon, Docker, Ubuntu Server, Windows 11, and Kali Linux.

The project demonstrates how open-source security technologies can be combined to build a practical SOC capable of collecting endpoint telemetry, monitoring network activity, detecting malicious behavior, performing threat hunting, and supporting incident investigation in a centralized environment.

The primary objective is to develop practical SOC engineering skills through deployment, attack simulation, detection, and analysis rather than theoretical cybersecurity concepts.

This repository is organized so a recruiter can understand the project in under three minutes:

README -> Architecture -> Installation -> Lab Setup -> Attack Simulations -> Threat Hunting -> Screenshots

## Objectives

- Build an enterprise-grade SOC lab using open-source technologies.
- Centralize endpoint and network telemetry.
- Simulate realistic cyber attacks.
- Detect malicious activities using SIEM and IDS.
- Perform threat hunting and event investigation.
- Document deployment, detections, and incident workflows.

## What This Lab Demonstrates

- Centralized SIEM monitoring with Wazuh and OpenSearch.
- Network intrusion detection with Suricata.
- Windows endpoint telemetry with Sysmon.
- Linux and Windows log collection through Wazuh agents.
- Attack validation through SSH brute force, Nmap reconnaissance, and endpoint activity.
- Threat hunting and investigation across host and network data.

## Architecture

```mermaid
flowchart TB
	Kali["Kali Linux (Attacker)"]
	Ubuntu["Ubuntu Server"]
	Windows["Windows 11"]

	Suricata["Suricata IDS"]
	UbuntuAgent["Wazuh Agent"]
	WindowsAgent["Wazuh Agent + Sysmon"]

	Manager["Wazuh Manager"]
	Indexer["OpenSearch Indexer"]
	Dashboard["Wazuh Dashboard"]

	Kali --> Ubuntu
	Kali --> Windows

	Ubuntu --> UbuntuAgent
	Ubuntu --> Suricata

	UbuntuAgent --> Manager
	Suricata --> Manager

	Windows --> WindowsAgent
	WindowsAgent --> Manager

	Manager --> Indexer
	Dashboard --> Indexer
```

The detailed system design lives in [docs/02-architecture.md](docs/02-architecture.md).

## Network Topology

| Machine | Purpose |
| --- | --- |
| macOS | Host machine |
| Ubuntu Server | Wazuh manager and Suricata sensor |
| Windows 11 | Endpoint under monitoring |
| Kali Linux | Attacker workstation |

## Stack

| Area | Technology |
| --- | --- |
| SIEM | Wazuh |
| Search and storage | OpenSearch |
| Network IDS | Suricata |
| Endpoint monitoring | Wazuh Agent |
| Windows telemetry | Sysmon |
| Host and target OS | Ubuntu Server, Windows 11 |
| Attacker workstation | Kali Linux |
| Deployment model | Docker |

## Lab Profile

| Category | Details |
| --- | --- |
| Host machine | MacBook Pro, Intel Core i9, 16 GB RAM, 512 GB SSD |
| Virtual machines | Ubuntu Server, Windows 11 Enterprise, Kali Linux |
| Goal | Build and validate a SOC-style detection environment |

## Project Statistics

| Metric | Value |
| --- | ---: |
| Virtual Machines | 3 |
| Operating Systems | 4 |
| Detection Platform | Wazuh SIEM |
| IDS | Suricata |
| Endpoints Monitored | 2 |
| Attack Simulations | 5+ |
| Detection Technologies | Wazuh, Sysmon, Suricata |
| Deployment | Docker |

## Repository Highlights

- Docker-based enterprise SOC deployment
- Multi-VM lab environment
- Centralized SIEM monitoring
- Network intrusion detection
- Endpoint telemetry collection
- Threat hunting workflows
- Attack simulation and validation
- MITRE ATT&CK aligned detections

## Core Outcomes

| Capability | Status |
| --- | --- |
| Wazuh SIEM deployment | ✅ |
| Windows endpoint monitoring | ✅ |
| Ubuntu endpoint monitoring | ✅ |
| Sysmon integration | ✅ |
| Suricata IDS | ✅ |
| Threat hunting workflows | ✅ |
| SSH brute force detection | ✅ |
| Security configuration assessment | ✅ |
| File integrity monitoring | ✅ |

## Mapped Attack Techniques

| Attack | Technique | ID |
| --- | --- | --- |
| SSH Brute Force | Brute Force | T1110 |
| Nmap Scan | Network Service Scanning | T1046 |
| PowerShell | Command and Scripting Interpreter: PowerShell | T1059.001 |
| Process Monitoring | Process Discovery | T1057 |

## Documentation

| Section | File |
| --- | --- |
| Installation | [docs/01-installation.md](docs/01-installation.md) |
| Architecture | [docs/02-architecture.md](docs/02-architecture.md) |
| Lab setup | [docs/03-lab-setup.md](docs/03-lab-setup.md) |
| Attack scenarios | [docs/04-attack-scenarios.md](docs/04-attack-scenarios.md) |
| Threat hunting | [docs/05-threat-hunting.md](docs/05-threat-hunting.md) |
| Troubleshooting | [docs/06-troubleshooting.md](docs/06-troubleshooting.md) |
| Future enhancements | [docs/07-future-enhancements.md](docs/07-future-enhancements.md) |
| Screenshots index | [screenshots/screenshots.md](screenshots/screenshots.md) |

## Attack Simulations

The lab validates the controls below and documents how each one is detected and investigated.

| Scenario | Attack Tool | Detection Platform |
| --- | --- |
| SSH Brute Force | SSH | Wazuh |
| Network Reconnaissance | Nmap | Suricata |
| Windows Telemetry | Sysmon | Wazuh |
| File Integrity Monitoring | Native Linux | Wazuh |
| Security Assessment | Wazuh SCA | Dashboard |

See the attack write-ups in [docs/04-attack-scenarios.md](docs/04-attack-scenarios.md).

## Deployment & Detection Screenshots

### Deployment

![Docker certificate generation](screenshots/docker-wazuh-certificates-generation.png)

### Dashboard

![Ubuntu threat hunting dashboard](screenshots/ubuntu-threat-hunting-dashboard.png)

### Attack Detection

![Kali Nmap host discovery](screenshots/kali-nmap-host-discovery.png)

### Windows Monitoring

![Windows Sysmon installation](screenshots/sysmon-installation-and-verification.png)

### Connectivity Validation

![Cross-VM connectivity](screenshots/cross-vm-ping-connectivity.png)

### Security Event Collection

![Windows agent configuration](screenshots/windows-agent-ossec-configuration.png)
![Suricata log collection validation](screenshots/suricata-ossec-log-collection-validation.png)

Full image notes are in [screenshots/screenshots.md](screenshots/screenshots.md).

## Lessons Learned

Throughout this project I gained practical experience in:

- Building a multi-VM SOC environment.
- Deploying Wazuh using Docker.
- Integrating endpoint and network telemetry.
- Troubleshooting agent connectivity.
- Configuring Suricata IDS.
- Performing attack simulations.
- Investigating alerts using threat hunting.
- Understanding SOC workflows from detection to investigation.

These experiences strengthened my understanding of SOC operations by connecting infrastructure deployment, telemetry collection, attack simulation, and security event investigation into a single practical environment.

## Skills Demonstrated

- Security Operations Center (SOC)
- Security Information and Event Management (SIEM)
- Threat Hunting
- Detection Engineering
- Intrusion Detection Systems (IDS)
- Endpoint Detection & Monitoring
- Incident Investigation
- Security Event Analysis
- Linux Administration
- Windows Security
- Docker
- Log Analysis
- File Integrity Monitoring
- Security Configuration Assessment
- Network Reconnaissance Detection

## Future Work

- Active Directory monitoring.
- Sigma rule integration.
- YARA malware detection.
- SOAR automation.
- Threat intelligence feeds.
- Email security monitoring.
- Zeek integration.
- Multi-node Wazuh cluster.

## Author

**Akshay Kumar Bolusani**

Computer Science Engineer

Interested in Cyber Security, Detection Engineering, Full Stack Development, and AI/ML.

---

This project was developed for educational purposes to simulate enterprise SOC workflows in a controlled lab environment.

If you found this project useful, consider giving it a star.

---

This project was developed for educational purposes to simulate enterprise SOC workflows in a controlled lab environment.
