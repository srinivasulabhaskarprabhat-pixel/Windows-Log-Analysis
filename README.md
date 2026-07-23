<p align="center">
<img src="https://github.com/srinivasulabhaskarprabhat-pixel/Windows-Log-Analysis/blob/main/windows%20poster.png" width="1000">
</p>

<h1 align="center">🛡️ Windows Log Analysis with Splunk</h1>

<h3 align="center">
SOC Analyst Quick Reference for Windows Event Log Investigation
</h3>

<p align="center">
<img src="https://img.shields.io/badge/Splunk-SIEM-success">
<img src="https://img.shields.io/badge/Windows-Event%20Logs-blue">
<img src="https://img.shields.io/badge/SOC-Tier%201-red">
<img src="https://img.shields.io/badge/MITRE-ATT%26CK-orange">
<img src="https://img.shields.io/badge/Project-Completed-brightgreen">
</p>

---

# 🚀 Overview

This project demonstrates how a SOC Analyst investigates Windows Security Events using Splunk. It covers common Windows attack techniques, important Event IDs, investigation workflow, log correlation, and MITRE ATT&CK mapping used during real-world incident response.

---

# 🎯 Topics Covered

- ⚡ PowerShell Execution
- 🔐 Brute Force Attack
- 👤 Account Discovery
- 📅 Scheduled Task Creation
- 📝 Registry Modification
- 👑 Account Creation & Privilege Escalation
- 🌐 RDP Logon Activity
- ⚙️ Windows Service Creation
- 🔥 Windows Firewall Changes
- 📂 File & Directory Activity
- 🛡️ Windows Defender Tampering
- 📤 Data Exfiltration Indicators

---

# 🛠 Technologies Used

- Windows Security Logs
- Windows Event Viewer
- Sysmon
- Splunk SIEM
- MITRE ATT&CK Framework

---

# 🔍 Investigation Workflow

```text
Alert Generated
      │
      ▼
Collect Windows Logs
      │
      ▼
Analyze Event IDs
      │
      ▼
Review Important Fields
      │
      ▼
Correlate Related Events
      │
      ▼
Identify IOC & Root Cause
      │
      ▼
Map to MITRE ATT&CK
      │
      ▼
Document & Respond
```

---

# 📋 Windows Event IDs

| Category | Event IDs |
|-----------|-----------|
| PowerShell | 4104, 4688, 4624 |
| Brute Force | 4625, 4624, 4776 |
| Account Discovery | 4720, 4726, 4688 |
| Scheduled Tasks | 4698, 4699, 4702 |
| Registry Changes | 4657, 4663, 4688 |
| Account Creation | 4720, 4732, 4672 |
| RDP Activity | 4624, 4625, 4778, 4779 |
| Windows Services | 7045, 7036, 4688 |
| Firewall Changes | 4946, 4947, 4948 |
| File Activity | 4663, 4656, 5145 |
| Defender Tampering | 5007, 5001, 1116, 4104 |
| Data Exfiltration | 5156, 5158, 4663, 4688 |

---

# 🛡️ MITRE ATT&CK Mapping

| Technique | ATT&CK ID |
|------------|-----------|
| PowerShell | T1059.001 |
| Brute Force | T1110 |
| Account Discovery | T1087 |
| Scheduled Task | T1053.005 |
| Registry Modification | T1112 |
| Create Account | T1136 |
| Remote Services (RDP) | T1021.001 |
| Windows Service | T1543.003 |
| Firewall Modification | T1562.004 |
| File & Directory Discovery | T1105 |
| Defender Tampering | T1562.001 |
| Data Exfiltration | T1041 |

---

# 📚 Skills Demonstrated

- Windows Event Log Analysis
- Splunk Log Investigation
- Sysmon Analysis
- Event Correlation
- Authentication Analysis
- Process Creation Investigation
- IOC Identification
- Threat Hunting
- Incident Response
- MITRE ATT&CK Mapping

---

# 🎓 Learning Outcomes

Through this project, I learned how to:

- Analyze Windows Security Event Logs.
- Investigate authentication and brute-force attacks.
- Detect PowerShell abuse and suspicious processes.
- Identify persistence techniques using Scheduled Tasks and Windows Services.
- Monitor Registry, Firewall, and Defender changes.
- Investigate file access and possible data exfiltration.
- Correlate multiple Windows Event IDs in Splunk.
- Perform Tier-1 SOC investigations using real-world workflows.

---

# 👨‍💻 Author

**Bhaskara Prabhat Srinivasula**

**Cybersecurity Enthusiast | SOC Analyst | Blue Team**

📧 **Email:** s.bhaskarprabhat@gmail.com

**GitHub:** https://github.com/srinivasulabhaskarprabhat-pixel

**LinkedIn:** https://www.linkedin.com/in/bhaskara-prabhat-srinivasula-96b7a32b6

---

<h3 align="center">

🛡️ "Logs Tell the Story — You Find the Truth."

</h3>
