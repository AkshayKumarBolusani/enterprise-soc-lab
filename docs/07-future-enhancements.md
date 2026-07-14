# Future Enhancements

This lab is already useful as a portfolio project, but it can be extended into something much closer to a production-style SOC environment.

## Planned Upgrades

- Active Directory monitoring.
- Sigma rule integration.
- SOAR workflows for response automation.
- Zeek network visibility.
- Threat intelligence feeds.
- Cloud workload monitoring.
- YARA-based malware detection.
- Comparison work with other detection stacks such as Elastic Defend.

## High-Value Addition

One of the strongest improvements would be regression testing for detections. Replaying saved PCAPs and event logs after a rule or configuration change would turn the lab into a repeatable validation environment instead of a one-time demo.

## Incident Report Extension

After the core documentation is complete, add a dedicated incident report section under docs/incidents/ with write-ups such as:

- ssh-bruteforce-report.md
- nmap-recon-report.md
- malware-detection-report.md

Each report should include:

- Executive summary
- Timeline
- Evidence
- Detection
- MITRE ATT&CK mapping
- Investigation
- Response
- Lessons learned

## Why This Matters

The lab already shows technical implementation. These additions would show analytical depth, repeatability, and the ability to communicate findings in a way that maps more closely to real SOC work.