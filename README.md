# HTB Academy — File Transfers

**Platform:** Hack The Box Academy  
**Module ID:** 24  
**Difficulty:** Medium  
**Tier:** 0  
**Estimated Time:** 3 hours  
**Cubes Earned:** 10  
**Status:** Completed

---

## Module Overview

This module covers file transfer techniques that leverage tools natively available on Windows and Linux systems. The approach is grounded in "living off the land" — relying on built-in OS utilities rather than external tooling, which matters significantly in environments where security monitoring, application whitelisting, or outbound firewall rules restrict what can be executed or downloaded.

The module is structured around a realistic engagement scenario: gaining RCE on an IIS server via unrestricted file upload, then needing to deliver a privilege escalation binary (PrintSpoofer) under constraints — PowerShell blocked by AppLocker, certutil filtered by web content policy, FTP blocked at the firewall, and eventually succeeding via SMB using Impacket's smbserver.

---

## Topics Covered

### Windows File Transfer Methods
- **PowerShell downloads** — `Invoke-WebRequest`, `Net.WebClient.DownloadFile`, `DownloadString` for in-memory execution
- **PowerShell uploads** — `Net.WebClient.UploadFile`, PSUpload.ps1 via Invoke-RestMethod
- **certutil** — `certutil -urlcache -f` for HTTP downloads; `-split` for large file segmentation
- **BITSAdmin** — Background Intelligent Transfer Service for asynchronous downloads
- **SMB** — Impacket `smbserver.py` to host shares; `net use` and UNC path copy from target
- **FTP** — `pyftpdlib` server on attacker; PowerShell and native FTP client on target
- **Base64 encode/decode** — `[Convert]::ToBase64String` and `[Convert]::FromBase64String` for clipboard-based transfers

### Linux File Transfer Methods
- **wget / curl** — HTTP/HTTPS/FTP downloads with output flag control
- **SCP** — Secure file copy over SSH, both upload and download
- **Netcat (nc)** — Raw TCP file transfer; listener/sender pattern
- **Python HTTP server** — `python3 -m http.server` for quick hosting
- **Base64 transfer** — Encode on source, decode on target; useful across restricted channels
- **/dev/tcp** — Bash built-in TCP redirection for environments without nc

### Upload Operations
- Setting up HTTP upload receivers (`uploadserver` Python module)
- Socat-based file uploads
- SCP push to attacker-controlled SSH server

### Detection and Evasion
- Common detection vectors: unusual LOLBins usage, non-standard ports, large base64 blobs in logs
- Techniques to blend into normal traffic: HTTPS, common ports (443, 80), legitimate-looking User-Agents
- File encryption before transfer to evade content inspection
- Changing file extensions and renaming binaries

### Web Servers for File Hosting
- Python HTTP server (Python 2 and 3)
- Nginx and Apache minimal configurations
- PHP one-liner server: `php -S 0.0.0.0:8000`
- Ruby: `ruby -run -e httpd`

---

## Key Tools Referenced

| Tool | Platform | Purpose |
|---|---|---|
| `Invoke-WebRequest` | Windows | HTTP download / upload |
| `Net.WebClient` | Windows | .NET-based HTTP transfer |
| `certutil` | Windows | HTTP download via LOLBIN |
| `BITSAdmin` | Windows | Async background download |
| `impacket-smbserver` | Linux | Host SMB share for Windows targets |
| `wget` / `curl` | Linux | HTTP/FTP transfers |
| `scp` | Linux/Windows | SSH-based file copy |
| `nc` (netcat) | Linux | Raw TCP transfer |
| `pyftpdlib` | Linux | Python FTP server |
| `python3 -m http.server` | Linux | Minimal HTTP server |
| `uploadserver` | Linux | Python HTTP upload receiver |
| `socat` | Linux | Advanced relay and file transfer |

---

## Completion Proof

![HTB File Transfers Module Completion](screenshots/completion.png)

---

## Notes

- This module is part of the **Penetration Tester Job Role Path** on HTB Academy.
- It serves as a reference module — techniques here are directly applicable when working through other HTB Academy modules and live HTB machines that require tool delivery.
- The module has no single correct approach; the correct method depends on what is available in the target environment and what the network/host controls permit.
- File integrity verification (MD5/SHA256 hashing) after transfer is treated as standard practice throughout the module.

---

*Completed by [6876h9](https://github.com/6876h9)*
