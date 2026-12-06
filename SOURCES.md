# Research sources — SOC Interview Playbook (working notes, not part of the repo)

Research was done 2026-11-30 by three parallel research passes. These notes record where the
Playbook's claims come from. The review document itself reads cleanly and does not carry
this bibliography; keep this file out of any GitHub upload unless Rizwan asks for it.

## 1. SOC interview expectations, formats, questions (2025–2026)

- https://tryhackme.com/resources/blog/soc-analyst-interview-guide
- https://wisemancybersec.com/soc-analyst-l1-interview-questions-and-answers/
- https://www.servicedesk-simulator.com/blog/posts/soc-analyst-interview-questions
- https://www.socsimulator.com/blog/soc-analyst-interview-questions
- https://hackzone.in/blog/soc-analyst-interview-questions-2025/
- https://app.grcwithgaurav.com/learn/soc-analyst-interview-questions
- https://epicdetect.io/blogs/scenario-based-soc-analyst-interview-questions-2026
- https://www.siemxpert.com/blog/top-25-soc-analyst-scenario-based-interview-questions-in-2026/
- https://cybersteps.de/en/blog/soc-analyst-interview-questions/
- https://securebydefault.io/interview-prep/soc-analyst
- https://www.octohires.com/blog/soc-analyst-interview-questions
- https://www.examcert.app/blog/soc-analyst-interview-questions-2026/
- http://theomnibuzz.com/why-traditional-cybersecurity-resumes-stopped-working-in-2026-and-what-modern-soc-teams-actually-test-for
- https://technicalustad.com/soc-analyst-interview-questions-and-answers/
- https://undercodetesting.com/soc-l1-interview-preparation-from-fundamentals-to-frontline-a-technical-deep-dive-into-siem-threat-hunting-and-incident-response-video/
- https://mlab.sh/blog/soc-l1-l2-revision-guide
- https://www.itprofessor.cloud/mssp-soc-analyst-interview-questions-microsoft/
- https://www.javapedia.net/microsoft-sentinel-interview-questions
- https://ai.techclick.in/blog/microsoft_sentinel_interview_qa

Key findings used: 3–4 interview rounds (HR screen 20–30 min, technical 45–60 min,
practical exercise 45–90 min or take-home, manager panel 30–45 min); Tier 1 judged on
applied triage reasoning, not memorised definitions; interviewers reward naming exact
log sources/fields, verdicts with confidence, scoping beyond one host, and clear tickets;
they penalise jumping to "block/reimage", closing on one clean reputation result,
confusing containment with eradication, and claiming MFA-passed sign-ins must be legitimate.

## 2. Windows / Sysmon IDs — verified against Microsoft Learn (primary)

- https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor
  (all 20 Windows IDs: 4624, 4625, 4634, 4648, 4672, 4688, 4697, 4698, 4702, 4720,
  4728, 4732, 4740, 4756, 4768, 4769, 4771, 4776, 1102)
- https://learn.microsoft.com/en-us/troubleshoot/windows-server/performance/troubleshoot-unexpected-reboots-system-event-logs
  (7045 — System log, Service Control Manager)
- https://learn.microsoft.com/en-us/sysinternals/downloads/Sysmon
  (Sysmon IDs 1, 3, 7, 8, 10, 11, 12, 13, 14, 22, 25; published 2026-09-10)
- https://www.freedesktop.org/software/systemd/man/251/journalctl.html
  (journalctl options — primary man page)

## 3. MITRE ATT&CK, Entra ID / Azure, free tools — verified

- https://attack.mitre.org/ (technique pages; ATT&CK v19.1–v20.1 in cited sources)
- https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-283a
- https://learn.microsoft.com/entra/architecture/security-operations-infrastructure
- https://learn.microsoft.com/entra/fundamentals/new-name (Azure AD → Entra ID rename)
- https://techcommunity.microsoft.com/blog/microsoft-security-blog/microsoft-security-in-action-deploying-and-maximizing-advanced-identity-protecti/4385307
- https://cyberdefenders.org/blog/azure-cloud-security/
- https://businesspcsupport.com/microsoft-entra-id-conditional-access-hardening-guide/
- https://utmstack.com/free-siem/ and https://utmstack.com/best-siem-for-home-lab/
- https://heimdalsecurity.com/blog/10-free-open-source-threat-hunting-tools/
- https://www.ja1sharma.com/blog/atomic-red-team-setup/ and https://daylight.ai/blog/atomic-red-team

## Corrections applied from verification (do not regress)

- T1218 is "System Binary Proxy Execution", NOT "Signed Binary Proxy Execution".
- T1110.002 is "Password Cracking", not "Credential Cracking".
- T1027 is "Obfuscated Files or Information".
- T1547.001 full name is "Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder".
- Windows Event ID 7045 is a System-log ID, not a Security-log ID.
- auditd `-k` keys are free-text labels (≤31 bytes); there is no fixed list of "key types".
- Port 8443: IANA name is `pcsync-https`; alt-HTTPS use is conventional only.
- Mailbox forwarding/inbox rules map to T1114.002 Remote Email Collection (not T1137).
- Entra ID renamed from Azure AD effective 1 Oct 2023; legacy MFA/SSPR portals retired
  30 Sep 2025; NSG flow logs retire 30 Sep 2027 (prefer VNet flow logs).
- Splunk Free: 500 MB/day, no alerting, single user, never expires.
- Wazuh: free GPLv2, no volume cap; quickstart 4 vCPU / 8 GB / 50 GB for up to 25 agents.

## Flagged as uncertain in the Playbook (verify before publishing)

- MITRE April 2026 release reportedly split Defense Evasion into Stealth + Defense
  Impairment — tactic labels for evasion techniques may read "Stealth" in the newest
  release. Check the live ATT&CK Navigator.
- Linux log/auditd rows and port rows: verified in multiple agreeing secondary sources
  citing the primaries, but the primary pages (Red Hat docs, IANA registry) were not
  opened directly in this pass.
- Exact current Wazuh / Sysmon version numbers and any Sentinel trial size: not verified
  from vendor pages; do not quote them in the repo.
