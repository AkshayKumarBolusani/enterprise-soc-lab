# Architecture Overview

Enterprise SOC Lab uses a compact multi-host design so the detection pipeline stays realistic without becoming difficult to maintain. The goal is to show how telemetry moves from the endpoints and network into a central SIEM where it can be searched, hunted, and investigated.

## High-Level Design

```mermaid
flowchart LR
    kali["Kali Linux (Attacker)"]
    ubuntu["Ubuntu Server"]
    windows["Windows 11"]

    suricata["Suricata IDS"]
    ubuntuAgent["Wazuh Agent"]
    windowsAgent["Wazuh Agent + Sysmon"]

    manager["Wazuh Manager"]
    indexer["OpenSearch Indexer"]
    dashboard["Wazuh Dashboard"]

    kali --> ubuntu
    kali --> windows

    ubuntu --> ubuntuAgent
    ubuntu --> suricata

    ubuntuAgent --> manager
    suricata --> manager

    windows --> windowsAgent
    windowsAgent --> manager

    manager --> indexer
    dashboard --> indexer

    classDef attack fill:#111827,stroke:#f59e0b,color:#ffffff,stroke-width:2px;
    classDef target fill:#1f2937,stroke:#60a5fa,color:#ffffff,stroke-width:2px;
    classDef security fill:#064e3b,stroke:#34d399,color:#ffffff,stroke-width:2px;
    classDef core fill:#312e81,stroke:#818cf8,color:#ffffff,stroke-width:2px;
    classDef display fill:#0f172a,stroke:#38bdf8,color:#ffffff,stroke-width:2px;

    class kali attack;
    class ubuntu target;
    class windows target;
    class suricata,ubuntuAgent,windowsAgent security;
    class manager,indexer core;
    class dashboard display;
```

## Design Goals

- Keep the environment small enough to run on a personal workstation.
- Separate the attacker, targets, and monitoring layers.
- Collect both endpoint and network telemetry.
- Make detections easy to validate and easy to explain.
- Preserve enough realism to support investigation and reporting.

## Data Flow

1. The attacker VM generates scan and authentication activity.
2. Ubuntu and Windows produce endpoint logs and security telemetry.
3. Suricata inspects network traffic and emits IDS alerts.
4. Wazuh Manager receives agent and IDS data.
5. OpenSearch indexes the events.
6. Wazuh Dashboard surfaces the data for search, hunting, and investigation.

## Component Roles

| Component | Role |
| --- | --- |
| Wazuh Manager | Central control plane that receives telemetry, evaluates rules, and generates alerts. |
| Wazuh Dashboard | Analyst interface for alert review, threat hunting, and case investigation. |
| OpenSearch Indexer | Search and storage layer used to index alerts and events for fast querying. |
| Docker | Hosts the Wazuh stack in containers for repeatable deployment and isolated services. |
| Ubuntu Agent | Collects Linux endpoint logs, file integrity data, and Suricata output from the Ubuntu VM. |
| Windows Agent | Forwards Windows event logs and endpoint telemetry from the Windows 11 VM. |
| Sysmon | Produces richer Windows process, network, and file activity telemetry. |
| Suricata | Network IDS that detects reconnaissance, brute-force activity, and suspicious traffic patterns. |
| Kali Linux | Attacker workstation used to simulate brute force, scanning, and validation exercises. |

## Security Outcomes

- SSH authentication failures are visible at the endpoint and in the SIEM.
- Nmap reconnaissance is observed through IDS alerts and correlated logs.
- Sysmon raises the fidelity of Windows telemetry for investigations.
- File integrity monitoring and security configuration assessment provide endpoint context.
- Alert review and threat hunting happen in a single dashboard.

For the deployment sequence, see [docs/01-installation.md](docs/01-installation.md).
