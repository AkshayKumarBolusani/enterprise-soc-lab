# Troubleshooting

This section captures deployment issues that were encountered and resolved while building the lab.

| Issue | Symptom | Root Cause | Fix |
| --- | --- | --- | --- |
| Docker daemon not running | `docker compose` commands failed immediately | Docker service was stopped or not started after reboot | Start Docker Desktop or the Docker daemon, then rerun the stack |
| Ubuntu disk full | Package installs failed and services became unstable | VM storage exhausted during logging and package updates | Expand the LVM volume and clean unused packages or logs |
| Wazuh Dashboard server not ready | Dashboard would not load or showed a startup loop | Backend services were still starting or unhealthy | Verify the manager and indexer are healthy, then restart the dashboard |
| Windows agent registration issues | Agent stayed disconnected after enrollment | Wrong manager address, key mismatch, or firewall restriction | Re-enroll the agent and confirm connectivity to the manager |
| Sysmon configuration | Missing or incomplete telemetry | Sysmon config not applied or Sysmon service not restarted | Reinstall or reapply the config and restart the service |
| Suricata interface mismatch | No IDS alerts or traffic on the wrong adapter | Interface name changed from `eth0` to `enp0s1` | Update the Suricata interface setting and restart the service |
| Missing Suricata rules | IDS ran but produced few or no alerts | Rule set was stale or not updated | Run `suricata-update` and reload the rule set |

## Configuration Changes

### Suricata

Modified network interface:

Before

```yaml
interface: eth0
```

After

```yaml
interface: enp0s1
```

### Wazuh

Added Suricata log ingestion:

```xml
<localfile>
	<log_format>json</log_format>
	<location>/var/log/suricata/eve.json</location>
</localfile>
```

### Sysmon

Installed Sysmon with the SwiftOnSecurity configuration profile.

## Practical Notes

- Check logs first; they usually point to the actual failure faster than the UI.
- Validate one service at a time when debugging the stack.
- Confirm time sync across the host and all VMs before investigating alert correlation.
