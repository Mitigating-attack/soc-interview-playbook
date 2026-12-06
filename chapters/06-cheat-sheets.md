# 06 — Cheat Sheets

> Part 6 of the SOC Interview Playbook. One-page quick references. Use these for revision the night before an interview — and check them against the primary sources, not against memory.
>
> **Verification note.** Windows and Sysmon IDs below were verified against Microsoft Learn (Appendix L — Events to Monitor, and the official Sysmon page). Linux and port rows rest on multiple agreeing secondary sources that cite the primary sources; they were not all checked against the primary page directly in this pass. Where a common belief is wrong, the table says so.

## Windows Security log — Event IDs

Source: Microsoft Learn, Appendix L — Events to Monitor.

| ID | Meaning |
|----|---------|
| 4624 | An account was successfully logged on. Check the logon type: 2 interactive, 3 network, 10 remote desktop. |
| 4625 | An account failed to log on. Group by source IP to spot spraying vs brute force. |
| 4634 | An account was logged off. |
| 4648 | A logon was attempted using explicit credentials — a user logged on with different credentials from the ones they started with. |
| 4672 | Special privileges assigned to a new logon — admin-level logon. |
| 4688 | A new process has been created. Check the command line and the parent process. |
| 4697 | A service was installed in the system (Security log — names the installer). |
| 4698 | A scheduled task was created. |
| 4702 | A scheduled task was updated. |
| 4720 | A user account was created. |
| 4728 | A member was added to a security-enabled global group. |
| 4732 | A member was added to a security-enabled local group. |
| 4740 | A user account was locked out. |
| 4756 | A member was added to a security-enabled universal group. |
| 4768 | A Kerberos authentication ticket (TGT) was requested. |
| 4769 | A Kerberos service ticket was requested. Many requests from one account = possible Kerberoasting. |
| 4771 | Kerberos pre-authentication failed. |
| 4776 | The domain controller attempted to validate credentials for an account (NTLM). |
| 1102 | The audit log was cleared. Always suspicious — check who did it and why. |

**7045 is not in this table on purpose.** Event ID 7045 ("a service was installed in the system") lives in the **System log**, not the Security log, and comes from the Service Control Manager. It is always on, but it does not reliably name the installer — unlike 4697. If you see 7045 without a matching 4697, do not assume you know who installed the service.

**PowerShell logging to know:** Event ID 4104 is PowerShell script-block logging — it records the actual script content. That is often the decisive evidence in a PowerShell investigation.

## Sysmon — Event IDs

Source: Microsoft Learn — Sysmon (Sysinternals). Log channel: `Applications and Services Logs/Microsoft/Windows/Sysmon/Operational`. Timestamps are UTC.

| ID | Event | What it tells you |
|----|-------|-------------------|
| 1 | Process creation | A process was created — full command line, parent process, hashes, ProcessGUID. |
| 3 | Network connection | A TCP/UDP connection, linked to a process. Disabled by default. |
| 7 | Image loaded | A DLL/module was loaded into a process — hashes and signature. Disabled by default, very noisy. |
| 8 | CreateRemoteThread | A process created a thread in another process — classic code-injection signal. |
| 10 | ProcessAccess | A process opened another process — for example, reading LSASS memory for credential theft. |
| 11 | FileCreate | A file was created or overwritten — for example, a malware drop in Startup, Temp, or Downloads. |
| 12 | RegistryEvent — object create/delete | A registry key or value was created or deleted. |
| 13 | RegistryEvent — value set | A registry value was written — for example, Run-key persistence. |
| 14 | RegistryEvent — key/value rename | A registry key or value was renamed, recording the new name. |
| 22 | DNS query | A process executed a DNS query. Windows 8.1 and later. |
| 25 | ProcessTampering | Process-hiding techniques detected — for example, process hollowing. |

Sysmon is a free Microsoft Sysinternals utility — it is **not** open source (Sysmon for Linux is MIT-licensed). It is an evidence source, not a SIEM: its logs need to go somewhere searchable.

## Linux — logs, sudo, auditd

| Item | Where / how |
|------|-------------|
| Authentication log — Debian/Ubuntu | `/var/log/auth.log` |
| Authentication log — RHEL / Rocky / AlmaLinux / Fedora | `/var/log/secure` |
| General system log | `/var/log/syslog` (Debian/Ubuntu) or `/var/log/messages` (RHEL) |
| Audit log | `/var/log/audit/audit.log` |
| Sudo entries | Lines tagged `sudo:` in the authentication log: `user : TTY=… ; PWD=… ; USER=root ; COMMAND=…` |
| Sudo session recording (optional, not default) | `Defaults log_output` writes to `/var/log/sudo-io`; replay with `sudoreplay` |
| Service logs | `journalctl -u sshd` (unit name is distro-dependent: `ssh` on some, `sshd` on others) |
| Login history | `last` |
| Running processes | `ps aux` |
| Network connections | `ss -tulpn`, `lsof -i` |
| Recently changed files | `find / -mtime -7` |

**auditd rules — two forms:**

- File watch: `-w /etc/passwd -p wa -k passwd_changes`
- Syscall rule: `-a always,exit -F arch=b64 -S execve -F euid=0 -k root_cmd`

Useful watches: `/etc/passwd`, `/etc/shadow`, `/etc/sudoers`, `/etc/ssh/sshd_config`. The accountability field in audit records is `auid` — the login user ID, which survives sudo and su.

**Correction — "auditd key types" do not exist.** The `-k` key on a rule is a free-text label chosen by the rule author (up to 31 bytes), not a fixed list. Do not print or quote a canonical list of key types; it does not exist.

**Rule persistence:** rules set with `auditctl` are lost on reboot. Persistent rules go in `/etc/audit/rules.d/*.rules` and are loaded with `augenrules --load`. List loaded rules with `auditctl -l`.

## Common ports & protocols

IANA names are given where they matter. Ports below were checked against multiple secondary sources citing the IANA registry; the registry page itself was not opened in this pass.

| Port | Transport | Service | Note |
|------|-----------|---------|------|
| 22 | TCP | SSH | Encrypted remote shell, SFTP, SCP. |
| 23 | TCP | Telnet | Plaintext remote shell — should be disabled. |
| 25 | TCP | SMTP | Server-to-server mail relay. |
| 53 | UDP + TCP | DNS | UDP normally; TCP for large responses and zone transfers. |
| 80 | TCP | HTTP | Unencrypted web. |
| 88 | TCP + UDP | Kerberos | AD authentication — KDC. |
| 135 | TCP (+UDP) | MS-RPC endpoint mapper | Start of DCOM/WMI. |
| 139 | TCP | NetBIOS Session Service | SMB over NetBIOS (legacy). |
| 443 | TCP (UDP for HTTP/3) | HTTPS | Web over TLS. |
| 445 | TCP | SMB / Microsoft-DS | Windows file and printer sharing directly over TCP. |
| 389 | TCP + UDP | LDAP | Directory queries, cleartext. |
| 636 | TCP | LDAPS | LDAP over TLS. |
| 1433 | TCP | Microsoft SQL Server | Default listener. |
| 3306 | TCP | MySQL / MariaDB | Default listener. |
| 3389 | TCP + UDP | RDP | Windows Remote Desktop. |
| 5985 | TCP | WinRM over HTTP | PowerShell Remoting, HTTP. |
| 5986 | TCP | WinRM over HTTPS | PowerShell Remoting, over TLS. |
| 8080 | TCP | HTTP alternate | Proxies, Tomcat, dev servers, admin consoles. |
| 8443 | TCP | Alt-HTTPS (de facto) | Commonly used for admin consoles and alt-HTTPS. **Uncertain:** IANA assigns 8443 to `pcsync-https`, not to a generic "https-alt" service. Treat alt-HTTPS use as conventional, not standard. |

The three to watch for internet exposure: **22, 445, 3389**.

## MITRE ATT&CK — quick map for this playbook

All IDs below were verified against MITRE ATT&CK. One correction: **T1218 is "System Binary Proxy Execution"**, not "Signed Binary Proxy Execution". T1110.002 is "Password Cracking" (not "Credential Cracking"), and T1027 is "Obfuscated Files **or Information**".

| Technique | Name | Where it appears here |
|-----------|------|----------------------|
| T1078 | Valid Accounts | Scenarios 1, 2, 3, 5 |
| T1110.001 | Brute Force: Password Guessing | Q&A B5, I1 |
| T1110.003 | Brute Force: Password Spraying | Q&A B5, Scenarios 1, 3 |
| T1110.004 | Brute Force: Credential Stuffing | Q&A (see B5) |
| T1059.001 | Command and Scripting Interpreter: PowerShell | Scenario 1, Q&A C6 |
| T1059.003 | Command and Scripting Interpreter: Windows Command Shell | Q&A (see C6) |
| T1003.001 | OS Credential Dumping: LSASS Memory | Q&A C4, G1 |
| T1547.001 | Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder | Q&A C10, G3 |
| T1053.005 | Scheduled Task/Job: Scheduled Task | Scenarios 1, 4 |
| T1543.003 | Windows Service | Scenario 4 |
| T1071.001 | Application Layer Protocol: Web Protocols | Scenario 4, Q&A E7 |
| T1071.004 | Application Layer Protocol: DNS | Q&A E2, I9 |
| T1048 | Exfiltration Over Alternative Protocol | Q&A B6, Scenario 5 |
| T1566.001 | Phishing: Spearphishing Attachment | Q&A F (phishing) |
| T1566.002 | Phishing: Spearphishing Link | Scenario 2 |
| T1552.004 | Unsecured Credentials: Private Keys | Listed for reference — not covered in the Q&A |
| T1558.001 | Steal or Forge Kerberos Tickets: Golden Ticket | Q&A G5 |
| T1558.003 | Steal or Forge Kerberos Tickets: Kerberoasting | Q&A G4 |
| T1486 | Data Encrypted for Impact | Scenario 4 |
| T1490 | Inhibit System Recovery | Scenario 4 (shadow-copy deletion) |
| T1496 | Resource Hijacking | Listed for reference — see Fundamentals Pack: Azure (crypto mining) |
| T1136 | Create Account | Q&A (see C1) |
| T1098 | Account Manipulation | Q&A (see C1) |
| T1027 | Obfuscated Files or Information | Q&A (see C6) |
| T1218 | System Binary Proxy Execution | Q&A C5, G7 |
| T1114.002 | Remote Email Collection | Scenarios 2, 3 (mailbox rules) |
| T1530 | Data from Cloud Storage | Scenario 5 |

**Uncertain — check before publishing:** one 2026 source notes that MITRE's April 2026 release split the **Defense Evasion** tactic into **Stealth** and **Defense Impairment**, so tactic labels for evasion techniques (for example T1027, T1218) may read "Stealth" in the newest release rather than "Defense Evasion". Check the live ATT&CK Navigator before quoting tactic names.
