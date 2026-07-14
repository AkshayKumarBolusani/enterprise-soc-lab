# Installation

This guide walks through the minimum sequence required to bring the lab online and verify that telemetry is flowing end to end.

## Prerequisites

- macOS host with enough capacity for three virtual machines.
- Virtualization platform such as VMware Fusion, VirtualBox, or UTM.
- Docker Desktop or a Docker Engine host for the Wazuh stack.
- Internet access for package installation and image pulls.
- A cloned copy of this repository.

## Setup Flow

1. Prepare the workspace.
   - Clone the repository and open it in VS Code.
   - Confirm the folder structure matches the documentation and screenshot references.

2. Start the container platform.
   - Install Docker if it is not already present.
   - Verify the daemon is running before deploying any services.

3. Deploy the Wazuh stack.
   - Start the manager, indexer, and dashboard with Docker Compose.
   - Wait for the services to report healthy and confirm the dashboard loads.

4. Bring up the Ubuntu endpoint.
   - Prepare the Ubuntu VM and install the Wazuh agent.
   - Enroll the agent and confirm that it appears online in the dashboard.

5. Bring up the Windows endpoint.
   - Install the Windows Wazuh agent on the Windows 11 VM.
   - Register it to the manager and confirm the first event data arrives.

6. Enable Windows telemetry.
   - Install Sysmon on the Windows VM.
   - Apply the Sysmon configuration profile and restart the agent if required.

7. Enable network visibility.
   - Install Suricata on the Ubuntu VM that monitors the lab network.
   - Confirm the correct interface is selected and the service starts cleanly.

8. Restart and verify.
   - Restart Docker, Wazuh services, the agents, and Suricata after configuration changes.
   - Review logs for enrollment, indexing, or interface errors.

9. Confirm data flow.
   - Open the Wazuh dashboard and verify alerts and event data are being indexed.
   - Check that endpoint and IDS telemetry show up in the expected views.

10. Run the lab exercises.
   - Execute the attack simulations documented in this repository.
   - Use the results to validate detections, hunts, and investigation steps.

## Validation Checklist

- Wazuh dashboard loads successfully.
- Ubuntu agent shows as connected.
- Windows agent shows as connected.
- Sysmon events appear in the Windows telemetry stream.
- Suricata alerts are visible for network activity.
- Search queries return recent endpoint and IDS events.

## Detection Flow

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

For the overall system layout, see [docs/02-architecture.md](docs/02-architecture.md).
