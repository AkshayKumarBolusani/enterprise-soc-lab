# Architecture Overview

This lab uses a small multi-host SOC stack. GitHub renders the diagram below directly, so it stays readable in the repository and on the project page.

```mermaid
flowchart TB
    kali[Kali Linux<br/>(Attack Machine)]
    recon[Nmap • Hydra • Reconnaissance]
    ubuntu[Ubuntu Server Target]
    suricata[Suricata IDS]
    agent1[Wazuh Agent]
    manager[Wazuh Manager<br/>(Docker)]
    indexer[Wazuh Indexer]
    dashboard[Wazuh Dashboard]
    windows[Windows 11<br/>Wazuh Agent<br/>Sysmon]

    kali --> recon --> ubuntu
    ubuntu --> suricata
    ubuntu --> agent1
    suricata --> manager
    agent1 --> manager
    manager --> indexer --> dashboard
    windows --> dashboard

    classDef attack fill:#111827,stroke:#f59e0b,color:#ffffff,stroke-width:2px;
    classDef target fill:#1f2937,stroke:#60a5fa,color:#ffffff,stroke-width:2px;
    classDef security fill:#064e3b,stroke:#34d399,color:#ffffff,stroke-width:2px;
    classDef core fill:#312e81,stroke:#818cf8,color:#ffffff,stroke-width:2px;
    classDef display fill:#0f172a,stroke:#38bdf8,color:#ffffff,stroke-width:2px;

    class kali attack;
    class ubuntu target;
    class suricata,agent1 security;
    class manager,indexer core;
    class dashboard display;
    class windows target;
    class recon attack;
```

## Features

- Enterprise SIEM deployment using Wazuh
- Docker-based infrastructure
- Windows endpoint monitoring
- Ubuntu endpoint monitoring
- Suricata IDS integration
- Sysmon endpoint telemetry
- Security Configuration Assessment (SCA)
- File Integrity Monitoring (FIM)
- Threat hunting dashboard
- SSH authentication monitoring
- SSH brute-force detection
- Nmap reconnaissance simulation
- Centralized log collection
- MITRE ATT&CK aligned detections

## Component Breakdown

| Component | Role |
| --- | --- |
| Wazuh Manager | Central control plane that receives agent data, evaluates rules, and generates alerts. |
| Wazuh Dashboard | Browser-based interface used for hunting, alert review, and case investigation. |
| OpenSearch Indexer | Search and storage layer that indexes alerts and events for fast querying. |
| Docker | Hosts the Wazuh stack in containers for repeatable deployment and isolated services. |
| Ubuntu Agent | Collects Linux endpoint logs, file integrity data, and Suricata alerts from the Ubuntu VM. |
| Windows Agent | Forwards Windows event logs and endpoint telemetry from the Windows 11 VM. |
| Sysmon | Produces enriched Windows telemetry for process, network, and file activity. |
| Suricata | Network IDS that detects reconnaissance, brute-force activity, and suspicious traffic. |
| Kali | Attacker workstation used to simulate brute force, scanning, and other validation exercises. |
