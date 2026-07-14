# Attack Scenarios

The scenarios below were used to validate that the lab produces useful detections, preserves the right context for investigation, and surfaces activity in a way that supports SOC analysis.

## SSH Failed Login and Brute Force

### Objective

Confirm that authentication failures are captured and that repeated failures become a high-signal security event.

### Activity

- Generate manual failed SSH logins from Kali.
- Run a brute-force attempt against the Ubuntu SSH service.

### Detection

- Ubuntu authentication logs are collected by the Wazuh agent.
- Repeated failures are visible as correlated events in the dashboard.

### MITRE ATT&CK

- T1110.001 - Brute Force: Password Guessing

### Investigation

- Review the source IP, username, and failure frequency.
- Correlate the endpoint log with the alert timeline in the dashboard.

### Outcome

- Brute-force noise becomes actionable when repeated failures are centralized and grouped correctly.

## Nmap Reconnaissance

### Objective

Detect scanning behavior before it escalates into exploitation.

### Activity

- Run host discovery and service enumeration scans from Kali.
- Repeat scans against the Ubuntu target to confirm visibility.

### Detection

- Suricata flags scan patterns and suspicious probing behavior.
- Wazuh records the associated network activity for review.

### MITRE ATT&CK

- T1046 - Network Service Scanning

### Investigation

- Confirm the scan source, target range, and scan type.
- Check whether the scan preceded any other suspicious activity.

### Outcome

- Reconnaissance is easier to defend when IDS and SIEM data are reviewed together.

## File Integrity Monitoring

### Objective

Validate that changes to monitored files are captured clearly enough for investigation.

### Activity

- Modify a watched file on the Ubuntu endpoint.
- Create and delete a test file in the monitored path.

### Detection

- Wazuh File Integrity Monitoring surfaces the file change activity.

### MITRE ATT&CK

- T1565.001 - Stored Data Manipulation

### Investigation

- Review the file path, change type, and user context.
- Determine whether the change was expected or suspicious.

### Outcome

- FIM is most useful when it is scoped to critical paths, not everything.

## Windows Event Collection

### Objective

Verify that Windows telemetry is being collected, normalized, and stored centrally.

### Activity

- Generate normal logon and process events on Windows 11.
- Compare routine administrative activity with test activity.

### Detection

- Windows event channel logs are ingested by the Wazuh agent.

### MITRE ATT&CK

- T1078 - Valid Accounts

### Investigation

- Review login history, process activity, and event source consistency.
- Determine whether the event pattern matches normal workstation use.

### Outcome

- Windows telemetry becomes valuable when the log sources are normalized and centralized.

## Sysmon Monitoring

### Objective

Capture richer Windows telemetry for process, network, and file activity.

### Activity

- Install Sysmon and apply the configuration profile.
- Trigger process creation and network activity on Windows 11.

### Detection

- Sysmon events provide high-fidelity visibility into endpoint behavior.

### MITRE ATT&CK

- T1057 - Process Discovery

### Investigation

- Correlate process creation, parent-child relationships, and network connections.
- Compare Sysmon events with standard Windows event logs.

### Outcome

- Sysmon turns Windows logging from useful into genuinely investigative.

## Suricata Validation

### Objective

Confirm that network IDS events are collected and mapped into the SIEM.

### Activity

- Generate reconnaissance and suspicious traffic from Kali.
- Verify Suricata is monitoring the correct network interface.

### Detection

- Suricata generates alerts for scan and suspicious traffic patterns.

### MITRE ATT&CK

- T1046 - Network Service Scanning

### Investigation

- Inspect the alert signature, protocol, and traffic direction.
- Confirm the alert matches the simulated exercise.

### Outcome

- IDS value depends on interface selection, tuning, and clear correlation.