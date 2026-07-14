# Attack Scenarios

Each exercise below follows the same pattern: objective, commands used, detection, MITRE mapping, investigation, and lessons learned.

## SSH Brute Force

### Objective

Validate that repeated authentication failures are detected and surfaced as a security event.

### Commands Used

- `hydra` against the Ubuntu SSH service
- Manual SSH login attempts from Kali for baseline validation

### Detection

- Authentication failures are logged by the Ubuntu agent.
- Repeated failures create a high-signal alert in Wazuh.

### MITRE Technique

- T1110.001 - Brute Force: Password Guessing

### Investigation

- Review the alert timeline and correlate source IP, username, and frequency.
- Validate the event against SSH logs on the Ubuntu VM.

### Lessons Learned

- Brute-force noise becomes actionable when it is correlated and thresholded correctly.

## Nmap

### Objective

Detect reconnaissance activity before it escalates into follow-on exploitation.

### Commands Used

- `nmap -sS`, `nmap -sV`, and targeted host discovery scans from Kali

### Detection

- Suricata flags scan behavior and suspicious probing patterns.
- Wazuh records the correlated network events.

### MITRE Technique

- T1046 - Network Service Scanning

### Investigation

- Confirm the scan source, target range, and scan type.
- Check whether the scan preceded additional suspicious behavior.

### Lessons Learned

- Reconnaissance is easiest to spot when IDS and SIEM data are viewed together.

## SSH

### Objective

Validate simple SSH authentication monitoring and failed-login visibility.

### Commands Used

- SSH login attempts with invalid credentials
- Baseline successful SSH login for comparison

### Detection

- Ubuntu authentication logs are collected by the Wazuh agent.
- Failed logins create a visible security trail in the dashboard.

### MITRE Technique

- T1110 - Brute Force

### Investigation

- Compare failed and successful sessions to isolate anomalous activity.
- Review the username, host, and timestamp correlation.

### Lessons Learned

- Even basic SSH monitoring is useful when it is paired with centralized review.

## FIM

### Objective

Confirm that file creation, modification, and deletion events are captured.

### Commands Used

- Edit a monitored file on the Ubuntu VM
- Create and remove a test file in the watched directory

### Detection

- Wazuh File Integrity Monitoring surfaces file change activity.

### MITRE Technique

- T1565.001 - Stored Data Manipulation

### Investigation

- Review file path, user context, and change type.
- Verify whether the change was expected or suspicious.

### Lessons Learned

- FIM is most valuable when it is scoped to critical paths, not everything.

## Windows Monitoring

### Objective

Validate that Windows event logs are being collected and indexed.

### Commands Used

- Generate logon, process, and security events on Windows 11
- Exercise normal administrative activity for baseline comparison

### Detection

- Windows Event Channel logs are ingested by the Wazuh agent.

### MITRE Technique

- T1078 - Valid Accounts

### Investigation

- Review login history, process activity, and event source consistency.
- Determine whether the event pattern matches normal workstation use.

### Lessons Learned

- Windows telemetry becomes meaningful when the log sources are normalized and centralized.

## Sysmon

### Objective

Capture richer endpoint telemetry for process, network, and file activity.

### Commands Used

- Install Sysmon and apply the Sysmon configuration profile
- Trigger process and network activity on Windows 11

### Detection

- Sysmon events provide high-fidelity visibility into endpoint behavior.

### MITRE Technique

- T1057 - Process Discovery

### Investigation

- Correlate process creation, parent-child relationships, and network connections.
- Compare Sysmon events with standard Windows event logs.

### Lessons Learned

- Sysmon is what turns Windows logging from useful to genuinely investigative.

## Suricata

### Objective

Validate that network IDS events are collected and mapped into the SIEM.

### Commands Used

- Run reconnaissance and suspicious network traffic from Kali
- Confirm Suricata is monitoring the correct network interface

### Detection

- Suricata generates alerts for scan and suspicious traffic patterns.

### MITRE Technique

- T1046 - Network Service Scanning

### Investigation

- Inspect alert signature, protocol, and traffic direction.
- Confirm the alert matches the simulated exercise.

### Lessons Learned

- IDS value depends on interface selection, tuning, and clear alert correlation.
