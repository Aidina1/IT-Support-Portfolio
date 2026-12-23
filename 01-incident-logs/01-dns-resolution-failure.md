# Incident: DNS Resolution Failure on Domain Workstation

**Category:** Networking / DNS  
**Affected Asset:** `CORP-LT-042` (Windows 11 Pro)  

## Reported Issue
User reported being connected to office Ethernet with no internet access and unable to open internal intranet pages or Outlook.

## Troubleshooting Steps
1. Checked physical link and IP configuration via `ipconfig /all`. Machine had a valid subnet IP (`10.20.14.88`) and default gateway (`10.20.14.1`).
2. Tested external connectivity by IP: `ping 8.8.8.8` succeeded with 0% packet loss.
3. Tested name resolution: `nslookup intranet.corp.local` and `nslookup google.com` both timed out.
4. Reviewed DNS server entries in `ipconfig /all` output—adapter was hardcoded to an old static DNS IP (`10.20.10.5`) instead of receiving current DNS servers from DHCP.

## Root Cause
Static DNS override left on the Ethernet adapter pointing to a decommissioned server.

## Resolution
* Removed the static DNS entry in IPv4 adapter properties and set DNS to obtain automatically via DHCP (`10.20.10.10` / `10.20.10.11`).
* Ran `ipconfig /flushdns` and `ipconfig /registerdns`.
* Verified internal intranet, Outlook, and external sites loaded normally.
