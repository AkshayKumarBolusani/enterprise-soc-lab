# Threat Hunting

Threat hunting in this lab is built around a simple idea: use the platform to ask better questions about suspicious activity, then validate those questions against endpoint and network evidence.

## Hunting Approach

1. Start with a hypothesis.
2. Search across host and network telemetry.
3. Correlate the activity with the alert timeline.
4. Confirm whether the behavior is expected, suspicious, or clearly malicious.
5. Document the result so the hunt can be repeated.

## Hunting Questions

- Which hosts are generating repeated authentication failures?
- Did a network scan occur before any other suspicious behavior?
- Are any Windows processes spawning with unusual parent-child relationships?
- Which files changed on monitored endpoints, and was the change expected?
- Do Suricata alerts line up with the same time window as endpoint activity?

## Evidence Sources

| Source | What it Provides |
| --- | --- |
| Wazuh alerts | Correlated security events and rule matches |
| Ubuntu logs | Authentication, system, and service activity |
| Windows event logs | Logon, security, and system activity |
| Sysmon telemetry | Process, network, and file-level detail |
| Suricata alerts | Network scan and IDS activity |

## Hunt Examples

### SSH Brute Force Hunt

- Review failed authentication bursts from the Ubuntu endpoint.
- Compare the source IP, account name, and time window.
- Confirm whether the pattern matches a test or a real attack.

### Reconnaissance Hunt

- Search for Nmap-style scan activity from Kali.
- Correlate Suricata alerts with endpoint activity on the target.
- Check whether the scan was followed by login attempts or file activity.

### Windows Process Hunt

- Review Sysmon process creation events.
- Look for unusual parent-child chains and newly spawned utilities.
- Compare the process history with normal workstation behavior.

### File Change Hunt

- Review monitored file changes on Ubuntu.
- Determine whether the change aligns with a legitimate maintenance action.
- Escalate only when the change is unexpected or tied to suspicious activity.

## Investigation Workflow

```mermaid
flowchart LR
    hypothesis[Hypothesis]
    search[Search Telemetry]
    correlate[Correlate Events]
    validate[Validate Behavior]
    document[Document Outcome]

    hypothesis --> search --> correlate --> validate --> document
```

## What Good Hunting Looks Like

- The analyst can explain why the activity matters.
- The evidence chain connects network, endpoint, and SIEM data.
- The result is recorded in a way that supports future reuse.
- The hunt produces either a confirmed issue or a defensible false positive.

## Screenshot References

Relevant evidence is captured in:

- [screenshots/ubuntu-threat-hunting-dashboard.png](../screenshots/ubuntu-threat-hunting-dashboard.png)
- [screenshots/windows-threat-hunting-dashboard.png](../screenshots/windows-threat-hunting-dashboard.png)