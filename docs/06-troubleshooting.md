# Troubleshooting

This section captures the most useful fixes discovered while building and validating the lab.

## Common Issues

| Issue | Symptom | Root Cause | Fix |
| --- | --- | --- | --- |
| Docker daemon not running | `docker compose` commands fail immediately | Docker service was stopped or not started after reboot | Start Docker Desktop or the Docker daemon, then rerun the stack |
| Wazuh services not ready | Dashboard does not load or loops during startup | Manager or indexer is still initializing | Wait for the backend to stabilize, then restart the dashboard |
| Ubuntu disk pressure | Package installs fail and services become unstable | VM storage is exhausted by logs and updates | Expand the volume and remove unused packages or logs |
| Windows agent disconnected | Agent stays offline after enrollment | Wrong manager address, key mismatch, or firewall restriction | Re-enroll the agent and confirm connectivity to the manager |
| Sysmon telemetry missing | Process and network data do not appear | Sysmon config was not applied or the service was not restarted | Reapply the profile and restart Sysmon and the agent |
| Suricata interface mismatch | No IDS alerts or traffic appears on the wrong adapter | Interface name changed after the VM booted | Update the Suricata interface setting and restart the service |
| Suricata rule gap | IDS runs but generates very few alerts | Rule set is stale or incomplete | Update the rules and reload the Suricata configuration |

## Configuration Notes

### Suricata Interface

Make sure the sensor points at the active lab interface, not a stale default.

### Wazuh Suricata Ingestion

Confirm that Suricata JSON output is being collected by Wazuh.

### Sysmon Baseline

Apply the Sysmon configuration profile before running the attack scenarios so the Windows telemetry is useful from the start.

## Recovery Workflow

1. Check the service logs first.
2. Validate the network path before changing the configuration.
3. Restart one component at a time.
4. Re-test the smallest possible signal, such as a ping, login, or scan.
5. Confirm the event appears in the dashboard before moving on.

## Practical Notes

- Time synchronization matters; mismatched clocks make correlation harder.
- Storage issues often look like application bugs but are usually volume pressure.
- If telemetry is missing, verify the source before assuming the dashboard is broken.
- Keep the test scope small so it is obvious which change fixed the issue.