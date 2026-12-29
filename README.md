# Wazuh Home Lab

Basic SOC lab to test endpoint monitoring, log collection, and alert triage on a Windows machine using Wazuh in Docker.

## Setup
- **SIEM:** Wazuh running in Docker.
- **Endpoint:** Separate Windows laptop running the Wazuh Agent (`WazuhSvc`), connected over local Wi-Fi.

![Active Endpoint](screenshots/01-wazuh-active-endpoint.png)

## Test 1: File Integrity Monitoring (FIM)
Goal: catch unauthorized edits to a local file in real time.

1. Created `C:\Sensitive_Bank_Data\customers.txt` with dummy data.
2. Added this to `C:\Program Files (x86)\ossec-agent\ossec.conf` inside `<syscheck>`:
   ```xml
   <directories check_all="yes" realtime="yes">C:\Sensitive_Bank_Data</directories>
   ```
3. Edited and saved `customers.txt`.

**Result:** Wazuh fired **Rule ID 550** (`Integrity checksum changed`) showing the exact file path, timestamp, and before/after file hashes (`MD5`/`SHA`).

![FIM Alert](screenshots/02-wazuh-fim-alert.png)

## Test 2: Failed Logins / Brute Force (MITRE T1110)
Goal: trigger and find repeated Windows logon failures.

1. Locked the Windows laptop (`Win + L`).
2. Entered the wrong password 3-4 times, then logged in normally.
3. Filtered **Threat Hunting** in Wazuh for Event ID `4625`.

**Result:** Logged Windows Event ID 4625 (authentication_failed) with host info during a Brute Force test, but mapped to MITRE ATT&CK T1531 (Account Access Removal) instead of T1110 as the failed attempt was low.

![Brute Force Alert 1](screenshots/03-wazuh-bruteforce-alert-1.png)
![Brute Force Alert 2](screenshots/03-wazuh-bruteforce-alert-2.png)
![Brute Force Alert 3](screenshots/03-wazuh-bruteforce-alert-3.png)



## Files
- `screenshots/01-wazuh-active-endpoint.png` — agent showing Active in Wazuh
- `screenshots/02-wazuh-fim-alert.png` — Rule 550 alert details and hash diff
- `screenshots/03-wazuh-bruteforce-alert-1.png` — Event 4625 alerts (overview)
- `screenshots/03-wazuh-bruteforce-alert-2.png` — Event 4625 alert details 
- `screenshots/03-wazuh-bruteforce-alert-3.png` — Event 4625 alert details part 2
