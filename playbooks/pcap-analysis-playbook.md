cat > playbooks/pcap-analysis-playbook.md <<'EOF'
# SOC Playbook: PCAP Analysis and Network Forensics

## Safety
- Extract objects to `~/pcaps/quarantine` with `chmod 700`
- Immediately run `chmod -x *` after extraction
- Hash with `sha256sum` and check VirusTotal by hash only
- Never execute extracted files

## Workflow
1. Triage: Statistics → Capture File Properties, Protocol Hierarchy, Conversations (sort by Bytes)
2. Attribution: filter DHCP/NBNS to map IP to hostname
3. C2/Beaconing: filter SYN packets and check timing intervals
4. Exfiltration: filter `ftp || ftp-data`, `smtp`, or large HTTP POSTs
5. Follow TCP Stream to read cleartext commands (`USER`, `PASS`, `STOR`, `DATA`)
6. Export Objects → quarantine → `chmod -x` → `sha256sum`
7. Document IOCs, timeline, and MITRE ATT&CK mapping
EOF
