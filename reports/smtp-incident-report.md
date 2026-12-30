cat > reports/smtp-incident-report.md <<'EOF'
# Incident Report: AgentTesla SMTP Exfiltration

## Summary
The same AgentTesla infection also attempted exfiltration via outbound SMTP, disguising stolen credentials as an image file using Quoted-Printable encoding.

## SMTP Details
- Sender/recipient: `director@igakuin.com`
- Subject: `PC Name: david.miller | VIP Recovery`
- Content-Type: `text/plain; charset=us-ascii`
- Transfer-Encoding: `quoted-printable`
- Disguised attachment: `image.png` (82,264 bytes metadata display)

## Decoded Payload
Decoded with CyberChef `From Quoted Printable`:
- PC Name: `DESKTOP-WE9H2FM`
- Date: `1/31/2025 8:23:08 PM`
- Client IP: `34.205.4.78`
- Location: Ashburn, Virginia, US
- Credentials: Amazon, LinkedIn, Facebook (`P@ssw0rd1!`)

## MITRE ATT&CK
- T1048.003 Exfiltration Over Alternative Protocol: SMTP
- T1027 Obfuscated Files or Information
EOF
