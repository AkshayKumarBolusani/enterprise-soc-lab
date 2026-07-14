# Installation

Start from a fresh machine and work through the setup in this order.

## Prerequisites

- macOS host with sufficient resources for three virtual machines
- Virtualization platform such as VMware Fusion, VirtualBox, or UTM
- Internet access for package installation and image pulls
- A cloned copy of this repository

## Step-by-Step Guide

1. Clone Repository
	- Clone the repository and open the workspace.
	- Confirm the folder structure matches the docs and config files in this project.

2. Install Docker
	- Install Docker Desktop or the Docker engine on the host or management VM.
	- Verify the daemon is running before deploying the stack.

3. Deploy Wazuh Stack
	- Start the Wazuh manager, indexer, and dashboard with Docker Compose.
	- Confirm the services come up cleanly and the dashboard is reachable.

4. Configure Ubuntu Agent
	- Prepare the Ubuntu VM and install the Wazuh agent.
	- Enroll the agent to the manager and confirm it appears online.

5. Configure Windows Agent
	- Install the Windows Wazuh agent on the Windows 11 VM.
	- Register it to the manager and verify event collection begins.

6. Install Sysmon
	- Install Sysmon on the Windows VM.
	- Apply the Sysmon configuration profile and restart the agent if needed.

7. Install Suricata
	- Install Suricata on the Ubuntu VM.
	- Confirm the correct interface is selected and the service starts cleanly.

8. Restart Services
	- Restart Docker, Wazuh services, the agents, and Suricata after configuration changes.
	- Check logs for enrollment, indexing, or interface errors.

9. Launch Wazuh Dashboard
	- Open the dashboard in the browser and validate index data is flowing.
	- Confirm the security events are visible in the detection views.

10. Perform Attack Simulations
	- Run the attack simulations documented in this repository.
	- Use the results to validate alerts, hunts, and incident analysis.

## Detection Workflow

```mermaid
flowchart TB
	 attack[Attack]
	 ids[Suricata / Wazuh Agent]
	 manager[Wazuh Manager]
	 indexer[OpenSearch Indexer]
	 dashboard[Wazuh Dashboard]
	 hunting[Threat Hunting]
	 investigation[Incident Investigation]

	 attack --> ids --> manager --> indexer --> dashboard --> hunting --> investigation
```
