cat > README.md <<'EOF'
# Wireshark PCAP Investigation: AgentTesla Data Exfiltration

## Overview
Analyzed two PCAP captures of an AgentTesla information-stealer infection exfiltrating stolen credentials over FTP and SMTP. Recovered exfiltrated credential artifacts, reconstructed timeline, and documented IOCs mapped to MITRE ATT&CK.

## Key Findings
- Victim host: `DESKTOP-WE9H2FM` (`10.1.31.101`), user `david.miller`
- FTP exfiltration to `93.89.225.40:21` via cleartext login and `STOR` upload
- Exfiltrated file: `PW_david.miller-DESKTOP-WE9H2FM_2025_01_31_20_24_25.html` (883 bytes)
- SMTP exfiltration to `director@igakuin.com` using Quoted-Printable payload disguised as `image.png`
- Credential reuse observed across Amazon, LinkedIn, Facebook, and mail accounts (`P@ssw0rd1!`)

## Exfiltration Method Comparison
| Feature | FTP Exfiltration | SMTP Exfiltration |
|---|---|---|
| Protocol | FTP (21 / 56246) | SMTP (25) |
| Encoding | Plaintext HTML upload | Quoted-Printable / fake image.png |
| Detection difficulty | Low (cleartext STOR) | Medium (blended email traffic) |
| MITRE ATT&CK | T1048 | T1048.003 |

## Deliverables
- [FTP Incident Report](reports/ftp-incident-report.md)
- [SMTP Incident Report](reports/smtp-incident-report.md)
- [PCAP Analysis Playbook](playbooks/pcap-analysis-playbook.md)
- [IOC List](iocs/iocs.csv)
- [Wireshark Filters](tools/display-filters.md)

## Safety / OPSEC
- No malware executed.
- Extracted artifacts quarantined and stripped of execute permissions (`chmod -x`).
- Sample source: Malware-Traffic-Analysis.net exercise (2025-01-31).

## MITRE ATT&CK
- T1048 Exfiltration Over Alternative Protocol
- T1555 Credentials from Password Stores
- T1082 System Information Discovery
- T1027 Obfuscated Files or Information
EOF

## Screenshots

### FTP Exfiltration
![01 FTP](screenshots/01-agent-tesla.png)
![02 FTP](screenshots/02-agent-tesla.png)
![03 FTP](screenshots/03-agent-tesla.png)
![04 FTP](screenshots/04-agent-tesla.png)
![05 FTP](screenshots/05-agent-tesla.png)
![06 FTP](screenshots/06-agent-tesla.png)
![07 FTP](screenshots/07-agent-tesla.png)
![08 FTP](screenshots/08-agent-tesla.png)
![09 FTP](screenshots/09-agent-tesla.png)

### SMTP Exfiltration
![10 SMTP](screenshots/10-agent-tesla.png)
![11 SMTP](screenshots/11-agent-tesla.png)
![12 SMTP](screenshots/12-agent-tesla.png)
![13 SMTP](screenshots/13-agent-tesla.png)
![14 SMTP](screenshots/14-agent-tesla.png)
![15 SMTP](screenshots/15-agent-tesla.png)
![16 SMTP](screenshots/16-agent-tesla.png)
![17 SMTP](screenshots/17-agent-tesla.png)
![18 SMTP](screenshots/18-agent-tesla.png)
![19 SMTP](screenshots/19-agent-tesla.png)
