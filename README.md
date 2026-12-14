# Windows SOC Threat Detection Using Splunk SIEM

## Project Overview

This project demonstrates a Security Operations Center (SOC) monitoring environment using Splunk Enterprise to analyze Windows Security Event Logs, detect brute-force login activity, correlate authentication events and generate automated security alerts.

## Objectives

- Collect and monitor Windows Security Event Logs.
- Detect failed and successful login attempts.
- Identify potential brute-force login activity.
- Detect successful authentication following multiple failed login attempts.
- Configure automated security alerts.
- Develop a SOC threat monitoring dashboard.

## Tools and Technologies

- Splunk Enterprise
- Windows 11
- Windows Event Viewer
- Search Processing Language (SPL)
- SIEM

## Windows Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |

## Project Architecture

Windows Security Logs → Splunk Enterprise → Log Analysis → Threat Detection → Automated Alerts → SOC Dashboard

## Detection Logic

The detection rule identifies successful authentication following five or more failed login attempts against the same monitored test account within a 60-minute window.

The scheduled alert executes every five minutes and generates a high-severity alert when matching activity is detected.

## Project Results

| Metric | Result |
|---|---:|
| Windows Security Events (24 hours) | 15,496 |
| Successful Logon Events (7 days) | 2,153 |
| Failed Logon Events (7 days) | 7 |
| Failed Attempts Before Successful Login | 6 |
| Total Triggered Alerts | 9 |
| High-Severity Alerts | 2 |

## Project Screenshots

### 1. Windows Security Log Collection

![Windows Security Logs](screenshots/01-windows-security-logs.png)

### 2. Failed Login Detection

![Failed Login](screenshots/02-failed-login.png)

### 3. Successful Login Detection

![Successful Login](screenshots/03-successful-login.png)

### 4. Brute Force Detection Results

![Brute Force Detection](screenshots/04-brute-force-detection.png)

### 5. SOC Threat Detection Dashboard

![SOC Dashboard](screenshots/05-soc-dashboard.png)

### 6. Scheduled Alert Configuration

![Alert Configuration](screenshots/06-alert-configuration.png)

### 7. Triggered Security Alerts

![Triggered Alerts](screenshots/07-triggered-alerts.png)

## MITRE ATT&CK Mapping

- T1110 – Brute Force
- T1078 – Valid Accounts (potential technique associated with suspicious successful authentication)

## Skills Demonstrated

- SIEM monitoring
- Windows log analysis
- SPL query development
- Threat detection
- Event correlation
- Security alert configuration
- Dashboard development
- Incident investigation

## Conclusion

The project successfully demonstrated the detection of suspicious authentication activity in a controlled Windows lab environment. Splunk correlated six failed login attempts followed by a successful login and generated automated high-severity alerts.

## Disclaimer

This project was developed in a controlled personal lab environment for cybersecurity learning and defensive security purposes. The simulated activity does not represent an actual system compromise.

## Author

**Emmanual Johnson**

BCA Graduate | Cybersecurity Student