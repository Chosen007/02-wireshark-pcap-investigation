cat > reports/ftp-incident-report.md <<'EOF'
# Incident Report: AgentTesla FTP Exfiltration

## Summary
On 2025-01-31, AgentTesla infected `DESKTOP-WE9H2FM` and uploaded a stolen credential HTML file to `93.89.225.40` over FTP using cleartext credentials.

## Victim
- IP: `10.1.31.101`
- Hostname: `DESKTOP-WE9H2FM`
- User: `david.miller`
- OS: Windows 11 Pro

## FTP Timeline
- Server: `93.89.225.40`
- Username: `pgizemM6`
- Password: `giz95Ffg` (cleartext)
- Setup: `OPTS utf8 on`, `TYPE I`, `PASV`
- Passive data port: `56246`
- Upload: `STOR PW_david.miller-DESKTOP-WE9H2FM_2025_01_31_20_24_25.html`
- Size: 883 bytes

## Extracted Artifact
The file contained system recon (OS, CPU, RAM, public IP) and cleartext credentials:
- Amazon, LinkedIn, Facebook
- `mail.millershomebrew.com` (IMAP/SMTP)
- Password reused: `P@ssw0rd1!`

## Recommended Actions
- Isolate host `DESKTOP-WE9H2FM`
- Reset user credentials and enforce MFA
- Block `93.89.225.40` at firewall
- Scan endpoint for AgentTesla persistence
EOF
