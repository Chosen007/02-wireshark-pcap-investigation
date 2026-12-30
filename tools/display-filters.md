cat > tools/display-filters.md <<'EOF'
# Wireshark Display Filters Used

- `ftp || ftp-data`
- `ftp.request.command == "USER" || ftp.request.command == "PASS"`
- `ftp.request.command == "STOR"`
- `smtp`
- `tcp.port == 21`
- `ip.addr == 93.89.225.40`
- `tcp.stream eq 3`
- `dns.qry.name.len > 50`
- `http.request.method == "POST" && http.content_length > 50000`
EOF
