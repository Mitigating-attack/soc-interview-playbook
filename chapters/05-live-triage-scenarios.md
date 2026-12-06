# 05 — Live Triage Scenarios

> Part 5 of the SOC Interview Playbook. Five realistic scenarios. Each one gives a short alert and log snippet, the investigation steps in order, what good looks like, and the wrong move.
>
> **All logs below are illustrative examples, written to look like real logs. They are not records of real incidents. Usernames, hostnames, and IP addresses are fictional.** Real logs vary by organisation, SIEM, and configuration; the values will differ, but the investigation method is the same. Times are shown in UTC and rounded for readability.
>
> Do these with a timer. A calm answer in 5 minutes beats a perfect answer in 20.

## How to work a scenario

1. Read the alert. Say out loud what rule fired and what it claims.
2. Validate: is the data behind it real?
3. Scope: who, what host, what is normal here?
4. Correlate: same indicator elsewhere, reputation, timeline.
5. Decide: verdict with confidence, and the next action.
6. Write the ticket note: what fired, what you checked, what you found, what you did, what happens next.

---

## Scenario 1 — The compromised employee account

**The storyline.** This is the same storyline as the SOC Day 2 video in the Blue Team Files series: a compromised employee account, followed through every stage. If you know that video, you know this story. If you do not, this scenario stands alone.

**The alert.** SIEM rule "Password spraying followed by successful logon" fired at 02:14 UTC.

**The log snippet (illustrative).**

```
02:01:44  4625  user=priya.sharma    src=203.0.113.7    logon_type=3  "failed logon"
02:01:47  4625  user=rahul.verma     src=203.0.113.7    logon_type=3  "failed logon"
02:01:51  4625  user=anita.kaur      src=203.0.113.7    logon_type=3  "failed logon"
... 38 more failures, 41 distinct accounts, one source IP, 11 minutes ...
02:12:03  4625  user=priya.sharma    src=203.0.113.7    logon_type=3  "failed logon"
02:14:26  4624  user=priya.sharma    src=203.0.113.7    logon_type=3  "successful logon"
02:16:10  4688  host=WKSTN-014  user=priya.sharma  process=powershell.exe  parent=explorer.exe
02:19:42  4698  host=WKSTN-014  user=priya.sharma  task="MicrosoftEdgeUpdate"  action=created
02:24:05  4688  host=WKSTN-014  user=priya.sharma  process=powershell.exe  command="powershell -enc <base64>"
```

**Investigation steps, in order.**

1. **Validate.** The rule matched: many failures, then a success, same source. Check the raw 4625 events to confirm the count and that the source IP is consistent.
2. **Scope.** Who is Priya Sharma — standard user or privileged? What is WKSTN-014 — her normal workstation? Is 203.0.113.7 a known VPN exit, a corporate egress, or an unknown external address? Check the reputation.
3. **Correlate.** Search for 203.0.113.7 across the estate: any other host, any other account? Check what the account did after 02:14 — the PowerShell launch at 02:16 and the scheduled task at 02:19 are the story continuing. Check the encoded PowerShell command (script-block logging, Event ID 4104) and the task's action: what does "MicrosoftEdgeUpdate" actually run, and from where?
4. **Decide.** This is a true positive with high confidence: a spraying pattern, a success from the same source, then encoded PowerShell and a new scheduled task within ten minutes. The account is compromised until proven otherwise.
5. **Act.** Escalate immediately as a likely account compromise. Recommend: disable the account, revoke sessions, isolate WKSTN-014, and hand Tier 2 the timeline. Do not wait to see what the scheduled task does.

**What good looks like.** A ticket with the timeline above, the source IP, the account, the host, the two post-logon events named, and the escalation. The analyst says "high confidence" and names what would change the verdict (nothing in the evidence so far would — the pattern is complete).

**The wrong move.** Closing it as a false positive because the user "probably just forgot her password" — forty-one accounts did not forget their passwords from one IP at 2 a.m. Or blocking the IP and closing the ticket while the scheduled task is still on the host.

**MITRE mapping.** T1110.003 Password Spraying, T1078 Valid Accounts, T1059.001 PowerShell, T1053.005 Scheduled Task.

---

## Scenario 2 — The phishing email that became a BEC attempt

**The alert.** A user reports a phishing email: "Urgent — update your payment details" from the finance director.

**The log snippet (illustrative).**

```
From: finance-director@acmecorp-support.com
Reply-To: finance-director@acmecorp-support.com
SPF: fail | DKIM: fail | DMARC: fail
Received: from mail.acmecorp-support.com (198.51.100.23)
Subject: Urgent — update your payment details
Link: https://acmecorp-support.com/invoice/verify (registered 2 days ago)
Recipients: 14 users in Finance
Clicks: 2 users clicked the link; 1 user entered credentials
```

**Investigation steps, in order.**

1. **Validate.** The headers are decisive: SPF, DKIM, and DMARC all fail, and the domain is a lookalike of the real company domain (acmecorp-support.com, not acmecorp.com), registered two days ago. Do not click the link; check its reputation and detonate it in a sandbox.
2. **Scope.** Fourteen people received it. Find all of them, not just the reporter. Two clicked, one entered credentials — that one user is the priority.
3. **Correlate.** Check the user who entered credentials: any logons from unusual locations since, any mailbox rules created, any OAuth consents granted, any emails sent from their account? Check whether the same sender or domain hit anyone else.
4. **Decide.** True positive, confirmed phishing with a credential compromise for one user. The other thirteen are exposed but not yet compromised.
5. **Act.** Reset the compromised user's password, revoke sessions, check inbox rules and consents, block the sender domain and IP, purge the email from all fourteen mailboxes, and tell the reporting user what happened. Escalate the compromised account to Tier 2.

**What good looks like.** The analyst scopes beyond the reporter, names the header evidence, and treats the credential entry as a compromise — not just a click. The ticket lists all fourteen recipients and the state of each.

**The wrong move.** Deleting the email from the reporter's mailbox and closing the ticket. Thirteen other people still have it, and one has already entered credentials.

**MITRE mapping.** T1566.002 Spearphishing Link, T1078 Valid Accounts, T1114.002 Remote Email Collection (mailbox rules used to collect and forward mail).

---

## Scenario 3 — Impossible travel, and the MFA trap

**The alert.** Entra ID Protection: impossible travel for user marcus.chen.

**The log snippet (illustrative).**

```
09:12:04  sign-in  user=marcus.chen  ip=198.51.100.44  location=London, UK
           device=compliant laptop  MFA=passed (number matching)  result=success
09:47:31  sign-in  user=marcus.chen  ip=203.0.113.91  location=Lagos, Nigeria
           device=unknown  MFA=passed (push approve)  result=success
           Conditional Access: location policy not triggered
10:05:12  audit log: mailbox forwarding rule created by marcus.chen
           forward to external address: marcus.chen.personal@example.com
```

**Investigation steps, in order.**

1. **Validate.** Two sign-ins 35 minutes apart from locations that cannot be travelled between. Check the IP owners: is either a VPN exit node or corporate egress?
2. **Scope.** Marcus Chen is a finance manager — privileged enough to matter. The second sign-in is from an unknown device, and it used push Approve rather than number matching.
3. **Correlate.** The mailbox forwarding rule created 18 minutes after the second sign-in is the decisive fact: the attacker is setting up persistence and data collection. Check for OAuth consents granted in the same window, and for any other sign-ins from 203.0.113.91.
4. **Decide.** True positive, high confidence: account compromise. The MFA pass does **not** clear it — session-token theft after adversary-in-the-middle phishing passes MFA without failing it.
5. **Act.** Revoke all sessions, reset the password, remove the forwarding rule, check consents and sent mail, and escalate immediately. Tell the user through a separate, verified channel — not by email to the compromised account.

**What good looks like.** The analyst names the forwarding rule as the confirmation, explains why the MFA pass does not clear the alert, and acts on the account rather than debating the travel time.

**The wrong move.** "It passed MFA, so it must be the user" — and closing the ticket. Or asking the user by email whether they are travelling.

**MITRE mapping.** T1078 Valid Accounts, T1110.003 Password Spraying (if the sign-in was preceded by failures — check), T1114.002 Remote Email Collection (mailbox forwarding rules).

---

## Scenario 4 — The ransomware precursor

**The alert.** EDR: mass file modification on server FILE-02, followed by a new service.

**The log snippet (illustrative).**

```
03:02:11  EDR  host=FILE-02  process=svchost.exe (unusual parent: explorer.exe)
03:02:40  Sysmon 1  host=FILE-02  process=vssadmin.exe  command="vssadmin delete shadows /all /quiet"
03:03:15  Sysmon 11  host=FILE-02  214 files modified in \\FILE-02\shared\ in 40 seconds
03:04:02  4698  host=FILE-02  task="BackupService" created, runs C:\Users\Public\svc.exe
03:04:30  7045  host=FILE-02  service "BackupService" installed
03:05:10  EDR  host=FILE-02  outbound connection to 198.51.100.77:443
```

**Investigation steps, in order.**

1. **Validate.** The EDR alert is real: mass file modification is visible in Sysmon Event ID 11, and `vssadmin delete shadows` is a classic ransomware step — deleting shadow copies so the victim cannot restore files.
2. **Scope.** FILE-02 is a file server holding shared data — high asset value. Check immediately whether other servers show the same pattern.
3. **Correlate.** The new service and scheduled task, both running a binary from `C:\Users\Public`, are persistence. The outbound connection at 03:05 may be command-and-control or exfiltration. Check the binary's hash and signature, and what the account that created the service was.
4. **Decide.** True positive, critical: ransomware in progress (T1486, Data Encrypted for Impact). Do not wait for a ransom note.
5. **Act.** Isolate FILE-02 immediately. Do not turn it off. Escalate as a critical incident with the timeline, and tell the shift lead to check every other server now. Preserve the ransom note if one appears, and a sample of encrypted files.

**What good looks like.** The analyst recognises `vssadmin delete shadows` for what it is, acts on the pattern rather than waiting for confirmation, and escalates with a timeline and a scope check already started.

**The wrong move.** Investigating quietly for an hour while encryption spreads, reimaging the server, or trying to restore from backup before scoping.

**MITRE mapping.** T1486 Data Encrypted for Impact, T1490 Inhibit System Recovery (shadow-copy deletion), T1053.005 Scheduled Task, T1543.003 Windows Service, T1071.001 Web Protocols.

---

## Scenario 5 — The public storage bucket

**The alert.** Defender for Cloud: blob container changed to public access, storage account `acmecorp-backups`.

**The log snippet (illustrative).**

```
14:02:19  Azure Activity Log  user=ops.admin@acmecorp.com
           operation: storage account access level changed → public
14:02:19  Entra audit log: role assignment — ops.admin activated "Storage Blob Data Contributor" via PIM
14:11:40  Storage diagnostic log: 312 blob reads from 198.51.100.120 (unknown IP)
14:12:05  Storage diagnostic log: 48 blob downloads, total 1.8 GB
14:20:00  Storage diagnostic log: reads continue from two more unknown IPs
```

**Investigation steps, in order.**

1. **Validate.** The change is real and in the Activity Log. Check whether it was a planned change: is there a change ticket, and did ops.admin intend this?
2. **Scope.** What is in the container? Backups may contain databases, credentials, or customer data. The asset value decides the severity.
3. **Correlate.** The reads began nine minutes after the change, from unknown IPs, and the volume is large. Check whether the reads are listing or downloading, which blobs were touched, and whether the same IPs appear in other logs. Check the PIM activation: was it the real admin, at a normal time, from a normal device — or was the admin account itself compromised?
4. **Decide.** This is at minimum a data-exposure incident, and possibly an exfiltration. The investigation matters more than the fix: restoring private access is quick, but what was already taken cannot be untaken.
5. **Act.** Restore private access and block public blob access at the account level, escalate with the list of blobs accessed and the volume, and preserve the diagnostic logs. If the admin account is suspect, revoke its sessions and treat it as a possible compromise.

**What good looks like.** The analyst investigates what was accessed *while* the container was public, not just the configuration change, and questions whether the admin's own account was the actor.

**The wrong move.** Fixing the setting and closing the ticket as a misconfiguration, with no check of what was downloaded in the eighteen minutes it was public.

**MITRE mapping.** T1530 Data from Cloud Storage, T1048 Exfiltration Over Alternative Protocol, T1078 Valid Accounts (if the admin account was abused).
