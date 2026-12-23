# Incident: Remote VPN Connected But SMB File Shares Unreachable

**Category:** Remote Access / VPN  
**Affected Asset:** `CORP-LT-063`  

## Reported Issue
Remote user connected successfully to the corporate VPN client and could access web apps, but received "Network path was not found" when opening `\\FS01\Operations`.

## Troubleshooting Steps
1. Confirmed VPN tunnel status was active and assigned an internal VPN pool IP (`172.16.40.22`).
2. Ran `ping FS01` — failed with "Ping request could not find host FS01."
3. Ran `ping 10.20.10.20` (direct IP of `FS01`) — succeeded.
4. Checked `nslookup FS01` — query was going out to the user's home ISP router (`192.168.1.1`) instead of the internal corporate DNS server (`10.20.10.10`).

## Root Cause
Home router's IPv6 DNS server took priority over the VPN adapter's IPv4 DNS settings, causing internal single-label hostnames to leak to public DNS.

## Resolution
* Verified `\\FS01.corp.local\Operations` resolved immediately using the FQDN.
* Adjusted the VPN virtual adapter interface metric to a lower value (`10`) so internal DNS queries route over the tunnel first.
* Flushed DNS cache (`ipconfig /flushdns`) and verified `\\FS01\Operations` opened normally.
