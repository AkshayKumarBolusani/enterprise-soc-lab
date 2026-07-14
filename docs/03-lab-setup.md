# Lab Setup

This document focuses on bringing the lab endpoints, sensors, and integrations into a working state after the core platform is installed.

## Lab Goal

The goal is not only to deploy the stack, but to confirm that each telemetry source is correctly onboarded and producing data that can be investigated in the dashboard.

## Environment Checklist

- Wazuh manager, indexer, and dashboard are running.
- Ubuntu endpoint is online and reachable from the management network.
- Windows 11 endpoint is online and reachable from the management network.
- Kali workstation can generate controlled scan and authentication activity.
- Suricata is monitoring the correct lab interface.

## Endpoint Onboarding

### Ubuntu

- Install the Wazuh agent.
- Register the agent with the manager.
- Confirm the agent is shown as active in the dashboard.
- Verify system logs and authentication events are being ingested.

### Windows 11

- Install the Wazuh agent.
- Enroll the endpoint with the manager.
- Install Sysmon and apply the Sysmon configuration profile.
- Confirm Windows security events and Sysmon telemetry are visible in Wazuh.

## Network Sensor Setup

### Suricata

- Install Suricata on the Ubuntu sensor host.
- Confirm the monitored interface matches the lab network adapter.
- Load the rule set and restart the service.
- Verify that Eve JSON events are being forwarded into the SIEM.

## Connectivity Validation

Validate the following before running any attack simulations:

| Check | Expected Result |
| --- | --- |
| VM-to-VM ping | Basic network connectivity succeeds |
| Agent enrollment | Ubuntu and Windows agents appear online |
| Dashboard queries | Recent events are searchable |
| Sysmon telemetry | Process and network events are visible |
| Suricata alerts | IDS events appear during test traffic |

## Validation Exercises

Run low-risk tests before the attack simulations:

1. Generate a normal SSH login attempt from a trusted host.
2. Confirm the event is logged on the Ubuntu endpoint.
3. Open a few Windows applications and verify Sysmon telemetry.
4. Run a simple Nmap discovery scan from Kali.
5. Confirm Suricata and Wazuh both surface the activity.

## Expected Outcome

At the end of lab setup, the environment should be ready for detection validation, threat hunting, and incident-style reporting without additional configuration changes.