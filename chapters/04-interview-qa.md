# 04 — Interview Q&A: 100 Questions

> Part 4 of the SOC Interview Playbook. 100 questions in 9 groups. Each entry has four parts: the question, what the interviewer is really testing, a strong answer, and the trap to avoid.
>
> The strong answers are short on purpose — 2–4 sentences or a few bullet points. They give the structure and the evidence to name, not a paragraph to memorise. Practise them out loud, in your own words.
>
> Cross-references: "Fundamentals" means the companion series SOC & SIEM Fundamentals; "Pack" means one of its eight rule packs. The detection behind many answers is explained in full there.

## How to use this chapter

- Do not read it start to finish like a book. Pick one group, answer each question out loud in under two minutes, then compare.
- If you cannot name a log source, an event ID, or a field for a question, that is the gap to fix — not the wording of the answer.
- Scenario questions (Group I) should be answered with the triage method from 03: validate, scope, correlate, decide, escalate.

---

## Group A — SOC fundamentals & triage (15)

### A1. What is a SOC, and why do organisations need one?

**Really testing:** Can you explain the job in plain language, not recite a definition?
**Strong answer:** A SOC is the team that watches an organisation's systems around the clock and responds when something looks wrong — the watcher, not just the locks. Attacks do not keep office hours, and no human can read the millions of log records a company generates each day, so the SOC's real value is triage: turning that noise into a short list of things that matter, and acting fast enough to limit damage. (Fundamentals Guide 01.)
**Trap:** A long textbook definition with no mention of triage, shifts, or what the team actually does all day.

### A2. Walk me through how you triage an alert from the moment you open it.

**Really testing:** Do you have a method, and do you follow it in order?
**Strong answer:** I validate the alert first — what rule fired and what it actually matched, checked against the raw log. Then I scope it: who is the user, what is the host, and what is normal for both. Then I correlate — the same indicator elsewhere, reputation, and a short timeline of what happened before and after. Then I decide: true positive, benign, false positive, or inconclusive, with a confidence level — and I act on it: close, monitor, or escalate, and write the ticket while the evidence is in front of me. (Full method in 03.)
**Trap:** "I would check the logs and see if it is real" — no order, no named sources, no verdict.

### A3. You have 200 alerts in your queue. How do you prioritise?

**Really testing:** Can you make risk-based decisions under load, rather than working top-to-bottom?
**Strong answer:** By severity and asset first, not by arrival time: critical alerts on important assets — domain controllers, internet-facing servers, privileged accounts — come first, then high-severity alerts, then the rest. I would also group duplicates: fifty alerts from one noisy rule are one problem, not fifty. And I would tell the shift lead early if the queue cannot be cleared inside the SLA, rather than silently falling behind.
**Trap:** "I would work through them one by one as fast as I can" — no prioritisation, no escalation of the queue itself.

### A4. What is the difference between an event, an alert, and an incident?

**Really testing:** Do you know the basic vocabulary precisely?
**Strong answer:** An event is something that happened in a log — a logon, a file creation. An alert is a notification that a detection rule matched one or more events. An incident is a confirmed security issue that needs a coordinated response. Most alerts never become incidents, and a Tier 1 analyst escalates a suspected incident — the incident is declared by Tier 2 or the incident lead, not by Tier 1 alone.
**Trap:** Using the three words interchangeably, or saying you would "declare an incident" as a Tier 1 analyst.

### A5. What is a false positive, and what is a benign true positive? Why does the difference matter?

**Really testing:** Do you understand tuning, or do you treat every closed alert the same?
**Strong answer:** A false positive is when the rule fired but the activity did not happen as the rule assumed — for example, a parsing error created a logon that never happened. A benign true positive is when the activity really happened and matches the rule, but it is legitimate — a scheduled vulnerability scan triggering a port-scan rule. The difference matters because the fix is different: a false positive means fixing the rule or the data, a benign true positive means tuning the rule so it does not fire on known legitimate activity — not disabling the rule.
**Trap:** Calling everything "a false positive" and saying you would disable the rule.

### A6. A detection rule fires 400 times a day and every alert is a false positive. What do you do?

**Really testing:** Tuning judgement — do you create a blind spot?
**Strong answer:** I would not disable the rule. I would first find out why it fires: read the rule logic, look at a sample of the alerts, and find what the false positives have in common — a specific host, a service account, a time window. Then I would suggest a narrow tuning change, like excluding that known legitimate source, and check what the rule would still catch afterwards. If I am not sure the tuning is safe, I would escalate it to the detection engineer rather than change it myself.
**Trap:** "I would turn the rule off" — that creates a blind spot an attacker can walk through.

### A7. What fields do you check first when you open an alert?

**Really testing:** Do you know what evidence matters?
**Strong answer:** The timestamp and the rule that fired, then the user and the host — who, and on what asset, and how important that asset is. Then the source and destination: IP addresses, and whether they are internal or external. Then the key fields for that alert type — for a logon alert, the logon type and failure count; for a process alert, the parent process and command line. Only then do I look at reputation or threat intelligence, because context comes before enrichment.
**Trap:** Listing generic fields with no order, or starting with threat intelligence before knowing who and what is involved.

### A8. What is the difference between Tier 1, Tier 2, and Tier 3?

**Really testing:** Do you know where you fit and what you are — and are not — expected to do?
**Strong answer:** Tier 1 triages: works the queue, does the first check, closes false positives, escalates the real ones. Tier 2 investigates escalated cases properly — timelines, scope, containment — and writes the incident record. Tier 3 hunts for hidden threats, does forensics, and builds and tunes detection rules. I am applying for Tier 1, so my job is fast, careful triage and clean escalation, not solving every incident alone. (Fundamentals Guide 01.)
**Trap:** Describing the tiers as just "junior, middle, senior" with no difference in the work, or claiming Tier 1 work you would do at Tier 3 depth.

### A9. How do you handle alert fatigue?

**Really testing:** Self-awareness and process, not stamina claims.
**Strong answer:** Alert fatigue is a real risk — after the hundredth identical alert, it is easy to stop looking properly. I handle it with method, not willpower: I work each alert through the same triage steps, I take short breaks between batches, and when I notice a rule firing constantly for nothing, I raise a tuning suggestion instead of silently ignoring it. If I catch myself rushing, I slow down on the next alert rather than pushing through. And I hand over honestly: if I am too tired to trust my own triage, I say so.
**Trap:** "I am good under pressure, it does not affect me" — everyone is affected; the honest answer is about method.

### A10. What is MTTD and MTTR, and why does a SOC measure them?

**Really testing:** Do you understand how a SOC judges itself?
**Strong answer:** MTTD, Mean Time to Detect, is how long on average between an attack starting and the SOC noticing it. MTTR, Mean Time to Respond, is how long between noticing and containing it. Shorter is better for both. They matter because they measure the outcome, not the effort — a SOC can be busy all day and still be slow to detect and respond.
**Trap:** Confusing the two, or defining them without saying why they matter.

### A11. What would you do if you were unsure whether an alert was real?

**Really testing:** Escalation judgement — the single most important Tier 1 trait.
**Strong answer:** I would not guess. I would gather the evidence I can in the time I have, state clearly what is missing, and escalate as inconclusive with my findings so far. A wrong escalation costs an hour of a Tier 2 analyst's time; a wrong close can miss a breach. No good SOC punishes a well-documented escalation that turns out to be nothing.
**Trap:** "I would close it and keep an eye on it" — with no monitoring, no review time, and no record, that is just closing it.

### A12. Explain the SOC's work to a non-technical manager in 30 seconds.

**Really testing:** Communication — can you drop the jargon?
**Strong answer:** "We watch the company's computers around the clock, like a security team watching cameras. When an alarm goes off, we check whether it is a real break-in or a false alarm, we stop it if it is real, and we write down exactly what happened so it does not happen again. Last night we checked [number] alarms; [number] were real, and here is what we did about them."
**Trap:** Answering with acronyms — SIEM, EDR, MITRE, IOC — to a non-technical audience.

### A13. What is threat intelligence, and how would a Tier 1 analyst use it?

**Really testing:** Do you know what intelligence is for on shift, not just the definition?
**Strong answer:** Threat intelligence is information about attackers — the indicators, tools, and techniques they are using — turned into something the SOC can act on. As a Tier 1 analyst I would use it to enrich an alert: is this IP, domain, or hash known-bad, and is this technique being used in active campaigns? But a clean reputation result does not clear an alert — it only means that source has not seen it — and intelligence is context for a decision, not the decision itself.
**Trap:** "I would check VirusTotal; if it is clean, it is a false positive" — one clean result proves very little.

### A14. What is the difference between an IOC and a TTP, and why should a SOC care?

**Really testing:** Pyramid of Pain thinking — do you understand what lasts?
**Strong answer:** An IOC (indicator of compromise) is a specific artefact: an IP address, a hash, a domain. A TTP (tactics, techniques, and procedures) is how the attacker behaves — the technique they use, like dumping LSASS memory. IOCs are easy for an attacker to change, so detections built only on IOCs go stale fast. Behaviour-based detections built on TTPs last much longer, which is why the SOC maps detections to MITRE ATT&CK techniques rather than just blocking indicators.
**Trap:** Treating IOCs as the whole detection strategy, or not knowing what TTP stands for.

### A15. Why do you want to work in a SOC, and why here?

**Really testing:** Motivation and honesty — and whether you have done any research.
**Strong answer:** Give a specific answer, not "I love cybersecurity". Name what draws you — triage, investigation, the shift rhythm, a lab project that hooked you — and name something real about this SOC: its stack, its sector, a recent public post or talk. Then connect the two: "I built a home lab with Wazuh and spent a month learning triage; I want to do that work for real, and your team works with [stack/sector], which is where I want to learn."
**Trap:** A generic answer that would fit any security job at any company.

---

## Group B — SIEM & log analysis (15)

### B1. What is a SIEM, and how does it work end to end?

**Really testing:** Can you explain the pipeline, not just expand the acronym?
**Strong answer:** A SIEM (Security Information and Event Management) collects logs from across the organisation, parses them into structured fields, normalises them into a common format, enriches them with context like asset and threat intelligence, correlates events against detection rules, and raises alerts for analysts to investigate. It also stores logs for investigation and compliance. The key point is the pipeline: collect, parse, normalise, enrich, correlate, alert, investigate. (Fundamentals Guide 02.)
**Trap:** "A SIEM is a tool that detects attacks" — with no pipeline, and no mention of logs as the input.

### B2. What is log normalisation, and why does it matter?

**Really testing:** Do you understand why the same event looks different from different sources?
**Strong answer:** Normalisation means converting logs from different sources into a common set of field names and formats — so a Windows logon, a Linux SSH login, and a firewall allow all become the same kind of "authentication" event with the same field names. Without it, every detection rule would need a separate version for every log source, and correlation across sources would be nearly impossible. Splunk calls its common model CIM; Elastic calls it ECS.
**Trap:** Confusing normalisation with parsing — parsing extracts fields from raw text; normalisation gives those fields common names and values.

### B3. What is the difference between parsing and normalisation?

**Really testing:** Precision with two terms candidates often blur.
**Strong answer:** Parsing is extracting structured fields from a raw log line — pulling the username, IP, and timestamp out of the text. Normalisation is the next step: mapping those fields into a common model so that, for example, Windows "4624" and Linux "Accepted password" both become an authentication success with the same field names. Parsing makes a log readable; normalisation makes different logs comparable.
**Trap:** Using the two words as synonyms.

### B4. Write a query to find failed logins followed by a successful login from the same IP.

**Really testing:** Can you think in queries, in any SIEM language?
**Strong answer:** In Splunk SPL, roughly: search failed logons, group by source IP, then look for a success from the same IP within a short window — for example, `index=windows EventCode=4625 | stats dc(user) as distinct_users by src_ip | where distinct_users > 5` to find the spray, then check for a 4624 from the same IP afterwards. In Sentinel KQL the same idea uses `SigninLogs` with `ResultType` and a `summarize` by IP address. The important part is the logic: count distinct accounts per source, not failures per account, and then check for the success that follows. I would state the logic first and then write the query in the SIEM the interviewer names.
**Trap:** Counting failures per user — that finds brute force against one account, not password spraying across many accounts.

### B5. How would you detect password spraying in a SIEM?

**Really testing:** Do you know the pattern, not just the name?
**Strong answer:** Password spraying is many accounts tried with a few common passwords from one source — so the detection is a low number of failures per account but a high number of distinct accounts per source IP, in a short window. A brute-force rule that counts failures per account will miss it. In the SIEM I would group authentication failures by source IP, count distinct usernames, and alert when that count crosses a threshold, then check whether any of those accounts later logged in successfully from the same IP. (Pack: Windows, Entra ID.)
**Trap:** Describing brute force (many passwords, one account) and calling it spraying.

### B6. How would you detect data exfiltration using a SIEM?

**Really testing:** Can you combine multiple signals instead of relying on one?
**Strong answer:** No single event proves exfiltration, so I would combine signals: a large volume of outbound traffic or uploads to an unusual destination, especially outside working hours; connections to personal cloud storage or newly registered domains; DNS queries with unusually long names, which can indicate DNS tunnelling; and the user context — is this normal for this person and this data? I would build a timeline: what data was accessed, when, and where it went, and escalate if the volume and the destination are both unusual.
**Trap:** "I would alert on large uploads" — with no baseline, no destination check, and no time context.

### B7. What is the difference between a correlation rule and a threshold rule?

**Really testing:** Do you understand rule types?
**Strong answer:** A threshold rule fires when one thing happens too many times — for example, more than ten failed logons in five minutes. A correlation rule fires when several different things happen together in a sequence or combination — for example, a failed logon, then a success, then a new scheduled task on the same host. Correlation rules catch attack chains; threshold rules catch volume. Both are needed, and the rule packs in the Fundamentals series explain the difference with examples. (Fundamentals Guide 05.)
**Trap:** Saying correlation is "more advanced" without explaining what it correlates.

### B8. What log sources would you want in a SIEM, and why?

**Really testing:** Breadth of log-source knowledge.
**Strong answer:** Authentication logs (Windows, Entra ID, VPN) to see who logged in where; endpoint logs (EDR, Sysmon) to see what ran on each host; network logs (firewall, proxy, DNS, Zeek) to see where traffic went; email gateway logs for phishing; and cloud audit logs (Azure Activity Log, Entra audit logs) for cloud changes. The point is coverage across identity, endpoint, network, and cloud — an attacker touches more than one of those, and the SIEM is where the pieces meet. (Fundamentals Guide 03.)
**Trap:** Naming only one category, or listing tools instead of log sources.

### B9. An alert fired, but the raw log shows nothing matching it. What do you check?

**Really testing:** Do you validate data before investigating the user?
**Strong answer:** I would suspect the data, not the user, first. I would check whether the log source is still sending logs, whether there is a parsing failure that dropped or changed the fields, whether the timezones or clock differ between the source and the SIEM, and whether the log was retained or rotated away. I would also check whether the rule is matching on a field that is empty or default in this source. If the data is broken, the fix is a pipeline fix, not a security investigation.
**Trap:** Investigating the user and host for an hour before checking whether the data is even there.

### B10. What is the difference between Splunk, Sentinel, QRadar, and Wazuh?

**Really testing:** Do you know the landscape, honestly, without pretending to be an expert in all of them?
**Strong answer:** They are all SIEMs, but with different homes: Splunk is a general log platform widely used in enterprises, with its own query language SPL; Microsoft Sentinel is cloud-native, built on a Log Analytics workspace, using KQL, and integrates closely with Defender and Entra ID; QRadar (IBM) uses AQL and is common in larger enterprises; Wazuh is free and open source, combining SIEM with endpoint monitoring. I have hands-on experience with [name the one or two you have actually used], and I know the concepts transfer — the query language changes, the triage does not.
**Trap:** Claiming deep experience in all four, or describing them as interchangeable.

### B11. How do you tune a rule without creating a blind spot?

**Really testing:** The tuning question, asked a second way — do you understand risk?
**Strong answer:** Tune narrowly: exclude a specific known-legitimate source, host, or pattern that explains the false positives, rather than raising the threshold for everyone or disabling the rule. Then verify what the rule would still catch — walk through a real attack scenario and check it still fires. Document the change and who approved it, and set a review date. If I am not sure the tuning is safe, I escalate to the detection engineer.
**Trap:** Any answer that makes the rule quieter without checking what it stops catching.

### B12. What is enrichment, and what would you enrich an alert with?

**Really testing:** Do you know what turns a raw alert into an investigation?
**Strong answer:** Enrichment is adding context to an alert from other sources: asset information (what the host is, how critical it is), identity (who the user is, their role, whether they are privileged), threat intelligence (is this IP or hash known-bad), and geolocation. Enrichment does not decide the verdict — it helps the analyst decide faster and with more confidence. A high-severity alert on a domain controller with a known-bad IP is a different case from the same alert on a test laptop with a clean IP.
**Trap:** Treating enrichment as investigation, or listing enrichment sources with no explanation of how they change the decision.

### B13. How long should logs be kept, and why?

**Really testing:** Do you understand retention as a trade-off?
**Strong answer:** Long enough to investigate incidents that are discovered late — attackers are often inside for weeks before detection — and to meet legal and compliance requirements, which vary by organisation and sector. But retention costs storage and money, and some logs are more valuable than others, so most SOCs keep hot, searchable logs for a shorter period and archive the rest for longer. There is no single correct number; the strong answer names the trade-off and says the organisation's policy decides.
**Trap:** Stating a specific number of days as a universal rule.

### B14. What is a SOAR, and how does it change Tier 1 work?

**Really testing:** Awareness of how SOCs are changing in 2025–2026.
**Strong answer:** SOAR (Security Orchestration, Automation and Response) automates the repetitive parts of triage and response — enriching an alert, checking reputation, opening a ticket, or isolating a host — through playbooks. It changes Tier 1 work by removing the mechanical steps, which means the analyst's job shifts to verifying the automated output, spotting what the automation missed, and making the judgement calls it cannot. It does not remove the analyst; it raises the bar for what the analyst must check.
**Trap:** Saying SOAR replaces analysts, or having no idea what it is.

### B15. You open an alert and the SIEM is down. What do you do?

**Really testing:** Calm process when the main tool fails.
**Strong answer:** I would not stop working. I would tell the shift lead immediately, because a SIEM outage is itself an incident for the SOC, and check whether logs are still being collected even if the console is down. I would fall back to the direct sources — EDR console, firewall logs, the host itself — for any urgent alerts, keep written notes of what I checked, and record everything in the ticket system so it can be correlated once the SIEM is back. And I would not close anything I cannot verify.
**Trap:** "I would wait for it to come back" — with no escalation, no fallback, and no record.

---

## Group C — Windows & endpoint (12)

### C1. Which Windows Event IDs do you rely on most, and what does each tell you?

**Really testing:** Do you know the IDs that matter, not just that IDs exist?
**Strong answer:** 4624 and 4625 — logon success and failure, and the logon type (2 interactive, 3 network, 10 remote desktop). 4688 — a new process was created, with the command line. 4720 — a user account was created. 4698 — a scheduled task was created, and 7045 in the System log — a service was installed. 4768 and 4769 — Kerberos ticket requests, useful for spotting Kerberoasting. And 1102 — the audit log was cleared, which is itself a red flag. I would name the ID, the meaning, and what I would do with it, not just recite a list. (Full table in 06.)
**Trap:** Listing twenty IDs with no meaning attached, or mixing up 4624 and 4625.

### C2. Walk me through analysing a suspicious logon in the Windows Event Log.

**Really testing:** Can you run a real investigation, step by step?
**Strong answer:** I would start with 4625 failures for the account, grouped by source IP and time — is this one IP failing against many accounts, or many failures against one? Then I would look for a 4624 success from the same IP: if the failures stop and a success follows, that is the moment to focus on. I would check the logon type — type 10 means remote desktop, type 3 means network — and the workstation name, then check what the account did after logging in: 4688 process creation, 4698 scheduled tasks, 4672 special privileges. One logon is a data point; the sequence after it is the investigation.
**Trap:** Looking at a single event in isolation and declaring a verdict from it.

### C3. What is Sysmon, and which Sysmon Event IDs matter most?

**Really testing:** Do you know the difference between Windows logs and Sysmon, and why both exist?
**Strong answer:** Sysmon is a free Microsoft Sysinternals tool that logs detailed endpoint activity Windows does not log by default — full command lines, parent processes, hashes, network connections, and process access. The IDs I reach for most: 1 process creation, 3 network connection, 8 CreateRemoteThread (code injection), 10 ProcessAccess (for example, reading LSASS memory), 11 file creation, and 22 DNS query. Sysmon is evidence, not a SIEM — its logs need to go somewhere searchable. (Full table in 06.)
**Trap:** Calling Sysmon a SIEM or an antivirus, or listing IDs without saying what each one detects.

### C4. What is LSASS, and why do attackers target it?

**Really testing:** Do you understand credential theft at the level an interviewer expects?
**Strong answer:** LSASS (Local Security Authority Subsystem Service) is the Windows process that handles authentication on a host — it holds credentials in memory, including password hashes and Kerberos tickets. Attackers target it because dumping its memory gives them credentials they can reuse to move to other machines, often without needing the password itself. Detection is Sysmon Event ID 10 (ProcessAccess) showing a process opening LSASS, and MITRE maps it to T1003.001 (OS Credential Dumping: LSASS Memory). The response is to isolate the host and treat any credentials on it as compromised until proven otherwise.
**Trap:** Saying "LSASS is a virus" or describing the attack without naming the detection.

### C5. What is a LOLBin, and how would you spot one being abused?

**Really testing:** Do you know living-off-the-land techniques?
**Strong answer:** A LOLBin (living-off-the-land binary) is a legitimate Windows tool — PowerShell, rundll32, mshta, regsvr32 — that an attacker uses for malicious purposes, so there is no malware file to find. I would spot abuse by looking at the context: the parent process (is Excel launching PowerShell?), the command line (is it encoded, or downloading from the internet?), and the network connection that follows. Sysmon Event ID 1 with the full command line is the key evidence. MITRE maps this to T1218, System Binary Proxy Execution.
**Trap:** Saying you would "block PowerShell" — it is a legitimate admin tool, and blocking it breaks real work.

### C6. How would you investigate suspicious PowerShell activity?

**Really testing:** Can you investigate the most common attacker tool on Windows?
**Strong answer:** I would look at the full command line first — encoded commands, download cradles, and remote execution are the red flags — then the parent process (what launched PowerShell?), then the network connections and files created afterwards. Windows PowerShell script-block logging (Event ID 4104) records the actual script content, which is often decisive. I would also check whether the activity matches a known admin task: a scheduled script doing the same thing every night is different from an encoded command launched from a Word document.
**Trap:** Treating all PowerShell use as malicious, or looking only at the process name with no command line.

### C7. What artefacts would you collect from a suspected compromised Windows host?

**Really testing:** Do you know what evidence matters, and in what order?
**Strong answer:** In order: isolate the host first through EDR so the evidence stops changing, then collect memory (for running processes and credentials), then the key logs — Security, Sysmon, and PowerShell logs — then the artefacts of persistence: scheduled tasks, services, registry Run keys, and recently created files. I would not reimage the host first, because that destroys evidence. I would record the exact time and method of every collection step, and hand the package to Tier 2 with a timeline.
**Trap:** "Reimage it and move on" — that destroys the evidence and tells you nothing about how the attacker got in or where else they are.

### C8. What is the difference between Event ID 4697 and Event ID 7045?

**Really testing:** Precision — this is a known trip-up, and interviewers use it.
**Strong answer:** Both relate to a service being installed, but they live in different logs and carry different detail. 4697 is in the Security log and needs auditing enabled; it names the account that installed the service. 7045 is in the System log, comes from the Service Control Manager, is always on, and does not reliably name the installer. So if I see 7045 without a matching 4697, I would not assume I know who installed it — I would look for the surrounding evidence instead.
**Trap:** Saying they are the same event, or listing 7045 as a Security-log ID.

### C9. A user reports their computer is "acting strangely". What do you do?

**Really testing:** Do you have a process for vague reports, not just for alerts?
**Strong answer:** I would take it seriously and make it concrete: ask what exactly is strange, when it started, and what changed just before. Then I would check the host in EDR — recent processes, network connections, and alerts — and check the user's recent logons and email for phishing. If anything looks suspicious, I would isolate the host and escalate; if it looks clean, I would document what I checked and why, and tell the user what to watch for. Vague reports are how real incidents often start.
**Trap:** Dismissing the report because there is no alert, or jumping straight to reimaging.

### C10. What is the Windows registry Run key, and why does it matter to a SOC analyst?

**Really testing:** Persistence knowledge.
**Strong answer:** Run keys are registry locations that Windows checks at logon and runs whatever they point to — a standard way for legitimate software to start automatically, and a standard way for malware to survive a reboot. I would hunt for persistence by looking for Run-key changes (Sysmon Event IDs 12 and 13), especially entries pointing to unusual locations like temporary folders or AppData, or to encoded commands. MITRE maps it to T1547.001, Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder.
**Trap:** Describing the registry in general terms without naming the Run key or the Sysmon IDs that show changes to it.

### C11. How do you tell a legitimate scheduled task from a malicious one?

**Really testing:** Judgement, not just knowledge of the ID.
**Strong answer:** I would check who created it (Event ID 4698), what it runs, and when: a task created by an administrator, running a known program from a normal path on a schedule, is likely legitimate. A task created by a standard user or a compromised account, running an encoded PowerShell command or a file in a temporary folder, especially created just after a suspicious logon, is not. I would also compare across hosts — a task that exists on one machine and nowhere else deserves a closer look than one deployed to the whole estate.
**Trap:** Treating every new scheduled task as malicious, or every scheduled task from an admin account as safe.

### C12. What is EDR, and how is it different from antivirus?

**Really testing:** Do you understand the tool you will use every day?
**Strong answer:** Antivirus mainly blocks known-bad files using signatures. EDR (Endpoint Detection and Response) records what happens on the host — processes, network connections, file and registry changes — and lets an analyst investigate, hunt, and respond: isolating a host, killing a process, collecting evidence. Antivirus asks "is this file known-bad?"; EDR asks "what did this do, and what else did it touch?" As a Tier 1 analyst I would use EDR to scope an alert beyond the single host and to contain a threat.
**Trap:** Saying EDR is "better antivirus" with no explanation of investigation and response.

---

## Group D — Linux (8)

### D1. How do you investigate failed SSH logins on a Linux host?

**Really testing:** Can you work a Linux log the way you work a Windows one?
**Strong answer:** I would look in the authentication log — `/var/log/auth.log` on Debian and Ubuntu, `/var/log/secure` on RHEL and its derivatives — for "Failed password" lines, grouped by source IP and username. Many failures from one IP against many accounts is password spraying; many failures against one account is brute force. Then I would check for an "Accepted password" from the same IP afterwards, check whether the account is privileged, and look at what the session did — `journalctl -u sshd` gives the service view. If a success followed the failures, I would escalate.
**Trap:** Not knowing the log path, or checking only one failure without grouping by source.

### D2. What does `sudo` logging tell you, and where do you find it?

**Really testing:** Do you know the Linux equivalent of privilege escalation evidence?
**Strong answer:** Sudo logs show who ran what as root, from where, and when — the lines are tagged `sudo:` in the authentication log, with the user, the terminal, the working directory, and the exact command. A sudo session opening is also logged. I would look for sudo use by accounts that should not have it, sudo running unusual commands, and sudo at unusual hours. The accountability field in the audit log is `auid` — the login user ID, which survives sudo — so I can tell who the person was, not just that root ran something.
**Trap:** Saying "I would check the sudo log" without naming the file or the format.

### D3. How would you spot persistence on a Linux host?

**Really testing:** Linux persistence knowledge.
**Strong answer:** I would check the usual persistence locations: cron jobs and systemd services and timers, SSH authorised keys (`~/.ssh/authorized_keys`), shell startup files, and newly loaded kernel modules. Then I would compare against the baseline: a cron job running a script from a temporary directory, an authorised key added recently for an account that never uses SSH keys, or a service nobody recognises are all worth investigating. Audit rules watching writes to those files — for example, `-w /etc/passwd -p wa -k passwd_changes` — make this much easier.
**Trap:** Only naming cron, or not knowing where authorised keys live.

### D4. What is auditd, and what would you use it for?

**Really testing:** Do you know the Linux audit system, and its limits?
**Strong answer:** Auditd is the Linux kernel auditing system: it records events like program execution, file access, and user actions into `/var/log/audit/audit.log`, according to rules you define. I would use it to watch sensitive files and privileged execution — for example, a rule logging every execution by root, or writes to `/etc/passwd`, `/etc/shadow`, and `/etc/sudoers`. Two things to know: rules set with `auditctl` are lost on reboot — persistent rules go in `/etc/audit/rules.d/` — and the `-k` key on a rule is a free-text label you choose, not a fixed list of key types.
**Trap:** Claiming there is a fixed list of "auditd key types", or not knowing rules are lost on reboot.

### D5. A Linux server is making many outbound connections at 3 a.m. How do you investigate?

**Really testing:** Can you work a network anomaly on Linux?
**Strong answer:** I would first find out what is connecting: `ss -tulpn` for listening and established connections, `ps aux` to see which process owns them, and `lsof -i` to tie processes to connections. Then I would check the destination — is it a known service, a cloud provider, or an unknown address? — and the timing and volume against the baseline. A backup job at 3 a.m. is normal; a web server connecting to an unknown address every few minutes is not. If the process is unfamiliar, I would check when its binary was created and what launched it, and escalate if it looks like beaconing or exfiltration.
**Trap:** Blocking the connections before knowing what process makes them, or ignoring the finding because "Linux servers always make connections".

### D6. What is the difference between `auth.log` and `syslog` on Linux?

**Really testing:** Do you know which log holds what?
**Strong answer:** `auth.log` (Debian/Ubuntu) or `secure` (RHEL) holds authentication and authorisation events — logins, SSH, sudo, PAM. `syslog` (or `messages` on RHEL) holds general system messages from services and the kernel. For a login investigation I go to `auth.log`; for a service failing to start I go to `syslog` or `journalctl`. Mixing them up wastes time and misses evidence.
**Trap:** Treating them as the same log, or not knowing the RHEL equivalents.

### D7. How would you check whether a Linux host has been rootkitted?

**Really testing:** Honesty about hard problems, plus the right first steps.
**Strong answer:** Honestly, a good rootkit is hard to detect from inside the compromised host, because it can lie to the tools you run on it. My first steps would be to compare the running system against a known-good baseline: unexpected kernel modules, hidden processes or files, binaries whose hashes differ from the package manager's records, and audit logs showing tampering. I would also check from outside the host — network traffic, SIEM logs — since those cannot be altered by the rootkit. If I suspect a rootkit, I would escalate rather than keep investigating on the host itself.
**Trap:** Claiming a single command proves a host is clean, or saying you would just run an antivirus scan.

### D8. What Linux commands would you use in a live investigation?

**Really testing:** Practical fluency, not a memorised list.
**Strong answer:** `journalctl -u <service>` for service logs, `grep` on the authentication log for failed and accepted logins, `ps aux` for running processes, `ss -tulpn` and `lsof -i` for network connections, `find / -mtime -7` for recently changed files, and `last` for login history. I would name the command and what it answers — "I want to know which process owns this connection, so I run `ss -tulpn`" — rather than reciting a list of commands with no purpose attached.
**Trap:** Listing commands without saying what question each one answers.

---

## Group E — Networking & firewall (10)

### E1. Explain TCP vs UDP, and the TCP three-way handshake.

**Really testing:** The most commonly failed basic — do you actually know it?
**Strong answer:** TCP is connection-oriented and reliable: it establishes a connection, orders packets, and retransmits lost ones. UDP is connectionless and unreliable: it sends packets with no guarantee of delivery or order, but with less overhead. The TCP three-way handshake is how a connection starts: the client sends SYN, the server replies SYN-ACK, the client replies ACK — and only then does data flow. A SOC analyst cares because most attacks use TCP, while DNS and some tunnelling abuse UDP.
**Trap:** Vague answers like "TCP is secure and UDP is fast" — TCP is not encrypted, it is reliable; that distinction matters.

### E2. What is DNS, and what does DNS tunnelling look like in logs?

**Really testing:** Do you understand the protocol attackers abuse most quietly?
**Strong answer:** DNS translates domain names to IP addresses, normally over UDP port 53. DNS tunnelling hides data inside DNS queries — typically very long subdomain names, a high volume of queries to one domain, and unusual query types — to bypass firewalls, since DNS is almost always allowed out. In logs I would look for long, random-looking subdomains, a single host making far more DNS queries than its baseline, and queries to newly registered or rare domains. Zeek's `dns.log` is the right place to look.
**Trap:** Saying "I would block DNS" — it is essential traffic; the answer is detection, not blocking.

### E3. What is the difference between an IDS and an IPS?

**Really testing:** A classic, precisely answerable question.
**Strong answer:** An IDS (Intrusion Detection System) watches traffic and raises alerts; it does not block anything. An IPS (Intrusion Prevention System) sits in the path of the traffic and can block or drop what it judges malicious. The trade-off is that an IPS can break legitimate traffic if it is wrong, so it is usually deployed more carefully, while an IDS is safe to deploy widely because it only observes. Suricata can do both; Zeek is a network security monitor — it records structured logs for hunting, not turnkey alerting.
**Trap:** Saying an IDS blocks traffic, or that they are the same thing.

### E4. Name the ports every SOC analyst should know, and what runs on each.

**Really testing:** Breadth of basic network knowledge.
**Strong answer:** 22 SSH, 23 Telnet (plaintext — should be disabled), 25 SMTP, 53 DNS, 80 HTTP, 88 Kerberos, 135 MS-RPC, 139 NetBIOS, 443 HTTPS, 445 SMB, 389 LDAP, 636 LDAPS, 1433 Microsoft SQL Server, 3306 MySQL, 3389 RDP, 5985 and 5986 WinRM (HTTP and HTTPS). The ones that matter most in triage are 22, 445, and 3389 exposed to the internet — those are the first things an attacker probes. (Full table in 06.)
**Trap:** Naming a few common ports but not knowing 445 or 3389, or not knowing which are dangerous when exposed.

### E5. What does a port scan look like in firewall logs, and how is it different from a host sweep?

**Really testing:** Can you read network evidence?
**Strong answer:** A port scan is one source probing many ports on one host — it is mapping what that host runs. A host sweep is one source probing one port across many hosts — it is looking for any host that runs that service. In firewall logs both show as many short connections from one source, often blocked, in a short window. A single blocked connection is normal internet noise; a scan pattern from one source is worth a closer look, and a scan followed by a successful connection to a found service is the escalation point. (Pack: Firewall & Network.)
**Trap:** Calling any blocked connection a scan, or not knowing the difference between the two patterns.

### E6. What is a stateful firewall, and how is it different from a stateless one?

**Really testing:** Do you understand the firewall you will read logs from?
**Strong answer:** A stateless firewall judges each packet on its own against a fixed rule — source, destination, port — with no memory of what came before. A stateful firewall tracks connections: it remembers that a packet is part of an established session and judges it in that context. Stateful is the standard today because it can allow return traffic for a connection you started while blocking unsolicited inbound traffic. For triage, the firewall log tells me whether a connection was allowed or denied, and which rule decided — that is the fact I need, not the firewall's brand.
**Trap:** Saying stateful means "more secure" without explaining connection tracking.

### E7. A host is beaconing to an external IP every 60 seconds. What do you do?

**Really testing:** Can you investigate command-and-control behaviour?
**Strong answer:** Regular, short, evenly spaced connections to an unfamiliar external address are the classic sign of beaconing — malware checking in with its controller. I would identify the process making the connections, check what it is and when it appeared, look at the destination's reputation and how long the pattern has run, and check whether other hosts beacon to the same address. If the process is unknown or the destination is suspicious, I would isolate the host and escalate — and I would not block the IP first without understanding it, because the beacon may be the only evidence of what the malware is doing. MITRE maps this to T1071, Application Layer Protocol.
**Trap:** Blocking the IP and closing the ticket — the malware is still on the host, and you have lost your view of it.

### E8. What is the difference between a proxy log and a firewall log?

**Really testing:** Do you know which log answers which question?
**Strong answer:** A firewall log records connections — source, destination, port, allowed or denied — at the network level. A proxy log records web requests — the full URL, the user, the method, the response — at the application level. If I want to know whether a host connected to an IP, I use the firewall log. If I want to know what website a user visited, or what file they downloaded, I use the proxy log. A good investigation often needs both: the firewall shows the connection, the proxy shows what was in it.
**Trap:** Treating them as interchangeable, or not knowing the proxy sees URLs.

### E9. What is ARP poisoning, and why would a SOC analyst care?

**Really testing:** Do you know a classic local-network attack?
**Strong answer:** ARP (Address Resolution Protocol) maps IP addresses to MAC addresses on a local network, and it has no authentication — so an attacker can send fake ARP replies claiming to be the gateway, and traffic meant for the gateway goes to the attacker instead. That is a man-in-the-middle position on the local network. A SOC analyst cares because it is a sign of an attacker already inside, and because it is detectable: duplicate MAC addresses for one IP, or a gateway MAC that suddenly changes. It is a local-network attack, not an internet one.
**Trap:** Describing it as an internet attack, or confusing ARP with DNS.

### E10. What is a VPN log useful for in an investigation?

**Really testing:** Can you use identity evidence from the network?
**Strong answer:** VPN logs show who connected, from which IP address, at what time, and for how long — and which internal resources they reached. That makes them key evidence for impossible-travel checks (the same user on VPN from two countries), for account-compromise investigations (a logon from a VPN exit node the user has never used), and for scoping (what did the session touch?). But a VPN exit node can also explain an odd location legitimately, so I would check the VPN record before concluding a sign-in location is impossible.
**Trap:** Treating a VPN IP as the user's real location without checking, or ignoring VPN logs entirely in a remote-access investigation.

---

## Group F — Incident response (12)

### F1. Walk me through the incident response lifecycle.

**Really testing:** Do you know the phases in order?
**Strong answer:** The standard lifecycle (NIST SP 800-61 Rev. 3 / SANS) is: Preparation — plans, tools, and roles ready before anything happens. Detection and Analysis — triage the alert, scope it, decide whether it is an incident. Containment — stop the damage spreading: isolate the host, disable the account, block the address. Eradication — remove the cause: delete the malware and persistence, close the vulnerability. Recovery — restore systems to normal, carefully, watching for reinfection. And Post-Incident Activity — the lessons-learned review, feeding fixes back into detection and process. Containment comes before eradication, always.
**Trap:** Mixing up containment and eradication, or skipping the lessons-learned phase.

### F2. What is the difference between containment and eradication?

**Really testing:** The most-tested distinction in incident response.
**Strong answer:** Containment stops the damage from spreading right now — isolate the host, disable the account, revoke the session, block the address. Eradication removes the cause — delete the malware and its persistence, remove the attacker's access, patch the vulnerability. Containment is fast and temporary; eradication is thorough and comes after scoping, because eradicating before you know the full scope lets the attacker come back through access you have not found yet.
**Trap:** Saying they are the same thing, or eradicating first.

### F3. Ransomware is found encrypting files on one server. What are your first steps?

**Really testing:** Can you act fast and in the right order under pressure?
**Strong answer:** Isolate the server immediately — through EDR or by disconnecting it from the network — so the encryption cannot spread. Do not turn it off: that loses memory evidence. Then escalate as a critical incident, note the exact time the encryption was found, and check whether the same ransomware is on other hosts — the SIEM and EDR will show it. Preserve the ransom note and a sample of encrypted files for identification, and do not delete anything. Wider decisions — backups, recovery, communication — belong to the incident lead, not to Tier 1.
**Trap:** Trying to decrypt files, paying the ransom, or reimaging the server before scoping — all destroy evidence or make recovery harder.

### F4. A host is beaconing to a known command-and-control IP. What do you do?

**Really testing:** Do you contain before you investigate further?
**Strong answer:** I would confirm the reputation of the IP and identify the process making the connections, then isolate the host — the beacon means the attacker may already have a channel into the network, so stopping it matters more than watching it. I would preserve the evidence (process, network connections, timeline), check whether other hosts contact the same IP, and escalate with the timeline and the indicators. I would not block the IP at the firewall first and close the ticket — the malware is still on the host.
**Trap:** Blocking the IP and closing the case, or watching the beacon for hours without containing it.

### F5. What is the difference between an event, an alert, and an incident — and who declares an incident?

**Really testing:** Precision under a second phrasing. (See also A4.)
**Strong answer:** An event is a log record of something that happened. An alert is a detection rule matching events. An incident is a confirmed security issue needing coordinated response. A Tier 1 analyst escalates a *suspected* incident with evidence; the incident is declared by Tier 2 or the incident lead against the organisation's criteria. The distinction matters because declaring an incident triggers a formal process — communications, roles, and reporting — that Tier 1 does not start alone.
**Trap:** "I would declare an incident" as a Tier 1 answer.

### F6. How do you scope an incident — how do you find out how far it spread?

**Really testing:** Can you think beyond one host?
**Strong answer:** I would take every indicator from the first host — the IP addresses, domains, hashes, usernames, and file paths — and search for them across the whole estate in the SIEM and EDR: same hash on another host, same IP contacted by another user, same account logging in elsewhere. I would also build a timeline around the first compromise and look for the same pattern before and after it. Scoping is a search for the same story on other machines, and it is not finished until I can say what is affected and what is not.
**Trap:** Investigating one host thoroughly and assuming the incident ends there.

### F7. What do you do in the first hour of a suspected data breach?

**Really testing:** Prioritisation when everything matters at once.
**Strong answer:** Contain first: isolate affected hosts, disable compromised accounts, revoke sessions. Preserve evidence: do not reimage or delete anything. Escalate to the incident lead with a short factual summary — what happened, what is affected, what you have done, what is still unknown. Start a timeline, because everything after the first hour depends on it. And communicate only through the incident channel: do not discuss a suspected breach on open channels or with people who do not need to know.
**Trap:** Investigating quietly for hours before telling anyone, or announcing a breach externally before it is confirmed.

### F8. What is a post-incident review, and why does it matter?

**Really testing:** Do you understand that incidents are for learning?
**Strong answer:** A post-incident review (lessons learned) is a structured meeting after an incident: what happened, what went well, what went badly, and what changes. Its output is concrete: a detection rule that would have caught the attack earlier, a runbook fix, a training gap, a process change. It matters because the same attack will come back — the review is how the SOC makes sure it does not succeed twice the same way. It is blameless: the goal is fixing the system, not blaming the analyst.
**Trap:** Treating the review as paperwork, or describing it as finding who made the mistake.

### F9. A critical vulnerability is announced, with active exploitation and no patch yet. What do you do?

**Really testing:** Can you handle a vulnerability with no clean fix?
**Strong answer:** I would first confirm whether we are exposed: do we run the affected product, and is it reachable? Then I would apply the vendor's mitigations — a configuration change, disabling a feature, a workaround — and hunt for the vendor's or CISA's indicators in our logs. I would brief the shift lead so the risk is visible, track the exposure until a patch exists, and document everything. "No patch" does not mean "no action" — mitigation and hunting are the action.
**Trap:** "There is nothing we can do until the patch arrives" — or patching without checking exposure first.

### F10. How do you decide whether to isolate a host?

**Really testing:** Judgement about a disruptive action.
**Strong answer:** I isolate when the evidence shows active malicious activity or a real risk of spread — malware running, data leaving, lateral movement — and when the cost of isolating is lower than the cost of leaving it connected. I consider what the host does: isolating a domain controller or a payment server has bigger consequences than isolating a single laptop, so for critical systems I would escalate fast and isolate on the incident lead's call if the runbook requires it. I would record the time, the reason, and who approved it.
**Trap:** Isolating every host with any alert, or refusing to isolate a clearly compromised host because it might inconvenience someone.

### F11. What is the chain of custody, and why does it matter?

**Really testing:** Do you know that evidence has rules?
**Strong answer:** Chain of custody is the documented record of who handled a piece of evidence, when, and what they did with it — from collection to storage to handover. It matters because evidence that cannot be shown to be intact and unaltered may be unusable, especially if an incident becomes a legal or disciplinary matter. In practice it means: record the time and method of every collection, work on copies where possible, store originals securely, and hand over with a written note.
**Trap:** Not knowing the term, or saying it only matters for the police.

### F12. You made a mistake in triage — you closed a real incident as a false positive. What do you do?

**Really testing:** Honesty and ownership. Interviewers ask this because everyone has a version of it.
**Strong answer:** I would say so immediately — to the shift lead, with the ticket number and what I missed — and help fix it: re-open the ticket, pull the evidence, and contain what needs containing. Then I would work out why I missed it: was the rule unclear, was I rushing, did I check the wrong log? And I would change something concrete, like a checklist step or a habit, so it does not happen the same way again. Hiding a mistake is far worse than making one; every analyst has made one.
**Trap:** "I have never made a mistake" — or describing the mistake without saying what you changed.

---

## Group G — Threat hunting & MITRE ATT&CK (8)

### G1. How do you use MITRE ATT&CK day to day, beyond knowing it exists?

**Really testing:** Is ATT&CK a tool for you, or a poster on the wall?
**Strong answer:** I use it three ways: to understand an alert — what technique fired, and what the attacker is trying to achieve; to plan detection — mapping which techniques we can see and which are blind spots, using the ATT&CK Navigator; and to communicate — saying "T1003.001, LSASS memory dumping" tells another analyst exactly what happened, without a paragraph. It is a shared language for attacker behaviour, not a checklist to memorise.
**Trap:** "I have studied the matrix" — with no example of using it in an investigation or a detection.

### G2. What is threat hunting, and how is it different from triage?

**Really testing:** Do you know the proactive half of the job?
**Strong answer:** Triage is reactive: an alert fires, and I decide what it means. Threat hunting is proactive: I start with a hypothesis — "if an attacker were in our network, where would they hide?" — and search the logs for evidence, even though no alert fired. Hunting finds the attacks the rules missed. It is usually a Tier 3 activity, but a Tier 1 analyst should understand it, because a hunt often starts from something a Tier 1 analyst noticed.
**Trap:** Saying hunting is "looking at alerts more carefully" — it starts without an alert.

### G3. You suspect persistence in the Windows estate. How do you hunt for it?

**Really testing:** Can you turn a hypothesis into a search?
**Strong answer:** I would start with a hypothesis — the most common Windows persistence is scheduled tasks, services, registry Run keys, and WMI subscriptions — and then search across the fleet for rare or unusual entries: tasks created recently, services with unusual paths, Run keys pointing to temporary folders or AppData, unsigned or encoded items. I would stack the results — what is common across many hosts is probably legitimate; what appears on one host is worth a look. And I would map what I find to MITRE: T1053.005 for scheduled tasks, T1547.001 for Run keys, T1543.003 for services.
**Trap:** Hunting on one host only, or listing persistence locations without saying how you would search for them.

### G4. Explain Kerberoasting at a high level, and how you would detect it.

**Really testing:** Can you explain a real attack simply, with detection?
**Strong answer:** In Active Directory, service accounts have passwords that are used to encrypt Kerberos service tickets. An attacker who can request a ticket for a service can take it offline and try to crack the password — that is Kerberoasting. Detection is in the Kerberos logs: Event ID 4769 showing one account requesting tickets for many different services, especially with RC4 encryption (type 0x17), which is weaker. A service account with a weak password is the risk; the fix is a long, random password and, where possible, stronger encryption. MITRE: T1558.003.
**Trap:** Describing the attack in detail but naming no detection, or confusing it with a golden ticket.

### G5. What is a golden ticket, and how is it different from Kerberoasting?

**Really testing:** Do you know the difference between two Kerberos attacks?
**Strong answer:** A golden ticket is a forged Kerberos ticket-granting ticket, made with the KRBTGT account's password hash — it gives the attacker access to anything in the domain, for as long as they want, because the ticket looks legitimate. Kerberoasting is different: the attacker requests real service tickets and cracks the service account password offline. A golden ticket needs the KRBTGT hash, so it means the attacker already has domain-level access; Kerberoasting only needs a normal account that can request tickets. MITRE: T1558.001 for the golden ticket, T1558.003 for Kerberoasting.
**Trap:** Using the two terms interchangeably.

### G6. What is the Pyramid of Pain, and why does it matter for detection?

**Really testing:** Do you understand which detections last?
**Strong answer:** The Pyramid of Pain ranks indicators by how hard they are for an attacker to change: hash values and IP addresses are easy to change, so detections built on them go stale fast; domain names and network artefacts are harder; tools are harder still; and TTPs — the attacker's behaviours — are hardest of all, because changing them means changing how they attack. The lesson for a SOC is to build detections on behaviour (TTPs mapped to MITRE ATT&CK) rather than only on indicators that rotate.
**Trap:** Not knowing the pyramid, or saying IOCs are the most valuable detection because they are the easiest to block.

### G7. How do you hunt for living-off-the-land activity?

**Really testing:** Can you hunt without a malware signature?
**Strong answer:** Living-off-the-land means the attacker uses legitimate tools — PowerShell, rundll32, mshta — so there is no malware file to find. I would hunt on behaviour: parent-child process relationships (is Word launching PowerShell?), command lines (encoded, downloading, or reaching the internet), and network connections from processes that should not make them. Sysmon Event ID 1 with the full command line, plus Event ID 3 for the network connection, is the core evidence. MITRE: T1218, System Binary Proxy Execution.
**Trap:** Hunting for file hashes — there is no malicious file, so hashes will not find it.

### G8. What is ATT&CK Navigator, and when would you use it?

**Really testing:** Do you know the practical tool, not just the framework?
**Strong answer:** ATT&CK Navigator is a free web tool from MITRE that lets you visualise the ATT&CK matrix — highlighting which techniques you have detections for, which are blind spots, and which an attacker or a hunt has covered. I would use it to map detection coverage, to plan a hunt, and to show in an incident which techniques the attacker used, so the team can see the gaps. It turns the matrix from a reference into a working map.
**Trap:** Not knowing it exists, or describing it as a training course.

---

## Group H — Cloud: Microsoft Entra ID & Azure (10)

### H1. What is Microsoft Entra ID, and how is it different from on-premises Active Directory?

**Really testing:** Do you know the cloud identity world, and the naming?
**Strong answer:** Microsoft Entra ID — formerly Azure Active Directory, renamed in October 2023 — is Microsoft's cloud identity service: it handles sign-ins, MFA, and access to cloud apps. On-premises Active Directory is the older directory for Windows networks, built around Kerberos and group policy. They are often connected — Entra Connect synchronises accounts — but they are different systems with different logs: Entra sign-in logs in the cloud, Windows Security logs on premises. In 2025–2026 content, say Entra ID, with "formerly Azure AD" on first use.
**Trap:** Calling it Azure AD with no mention of the rename, or treating cloud and on-premises AD as the same system.

### H2. What is Conditional Access, and what would you use it for?

**Really testing:** Do you know the main cloud control?
**Strong answer:** Conditional Access is an if-then policy engine in Entra ID: if a sign-in matches certain conditions — user, device, location, risk — then apply a requirement, like MFA, or block access. I would use it to block legacy authentication, require MFA for administrators, and require compliant devices for sensitive apps. It needs Entra ID P1. In triage, the Conditional Access result in the sign-in log tells me whether a policy applied, failed, or was not triggered — which is often the key fact in an impossible-travel investigation.
**Trap:** Describing it as "a firewall for the cloud" or not knowing it needs P1.

### H3. What is MFA fatigue, and how do you stop it?

**Really testing:** Do you know a current attack, not just the concept of MFA?
**Strong answer:** MFA fatigue — also called push bombing — is when an attacker spams a user with MFA push approvals until the user taps Approve just to make it stop. The fix is number matching in Microsoft Authenticator, so the user must type a number shown on the sign-in screen instead of just tapping Approve, and better still phishing-resistant MFA like FIDO2 security keys, Windows Hello, or passkeys. Simple Approve/Deny push and SMS are the weak forms. If I see many MFA prompts for one user in a short window, I treat it as an attack, not a user error.
**Trap:** Saying "enable MFA" as if any MFA stops it — the weak forms of MFA are exactly what this attack abuses.

### H4. What is impossible travel, and how do you investigate it?

**Really testing:** The most common cloud scenario question — do you know the investigation, not just the name?
**Strong answer:** Impossible travel is when the same user signs in from two places too far apart to travel between in the time available. I would check the IP addresses and their owners — is one a VPN exit node, a corporate egress, or a known anonymiser? — the device compliance, the user agent, and what was accessed. Crucially, an MFA pass does not clear it: an attacker who stole a session token through adversary-in-the-middle phishing can pass MFA without failing it. If it is real, I would revoke sessions, reset the password, and check for mailbox rules and OAuth consents the attacker may have created. (See Scenario 3 in 05.)
**Trap:** "It passed MFA, so it must be the user" — the most common wrong answer to this question.

### H5. What are Entra ID sign-in logs and audit logs, and what is in each?

**Really testing:** Do you know which cloud log holds what?
**Strong answer:** Sign-in logs record authentication attempts: who signed in, from where, with what result, whether MFA passed, and the Conditional Access outcome — including the error code (for example, 50126 for invalid credentials, useful in password-spraying detection). Audit logs record changes: role assignments, group changes, application registrations, and policy changes. Sign-in logs answer "who got in?"; audit logs answer "what changed?" Both need Entra ID P1/P2 and are kept in the portal for 30 days unless exported to a Log Analytics workspace or Sentinel.
**Trap:** Treating them as one log, or not knowing the 30-day portal retention.

### H6. What is Privileged Identity Management (PIM), and why does it matter?

**Really testing:** Do you know just-in-time administration?
**Strong answer:** PIM is Entra ID's just-in-time privileged access: instead of standing administrator accounts that are always active, an admin activates a role when needed, with MFA, an approval, and a time limit. It matters because standing admin accounts are the attacker's best target — if an account is only privileged for an hour, the window to abuse it is small. It needs Entra ID P2. In an investigation, I would check whether a privileged role was activated through PIM or was standing, and always mention the two cloud-only break-glass Global Admin accounts that are excluded from Conditional Access.
**Trap:** Not knowing PIM is just-in-time, or not knowing it needs P2.

### H7. What is legacy authentication, and why is it dangerous?

**Really testing:** Do you know the cloud's weakest door?
**Strong answer:** Legacy authentication is the older protocols that cannot do MFA — IMAP, POP3, SMTP AUTH, and older Exchange clients. An attacker who has a password can sign in through them and bypass MFA entirely. The fix is to block legacy authentication with a Conditional Access policy targeting Exchange ActiveSync clients and other clients. The old legacy MFA and self-service password reset portals were retired on 30 September 2025, so the converged Authentication methods policy is now the place to manage this.
**Trap:** Saying "we have MFA, so we are safe" without checking whether legacy authentication is blocked.

### H8. A storage blob container is suddenly public. How do you investigate?

**Really testing:** Can you work a cloud misconfiguration as a security incident?
**Strong answer:** I would check the audit and Activity logs for who changed the access level and when, and check the storage diagnostic logs for access since the change — what was listed, downloaded, or shared. A public container is a high-fidelity exfiltration signal, especially if it holds sensitive data, so I would treat it as a possible data exposure, not just a configuration mistake: check what was accessed, from where, and whether the data was copied. The fix is to restore private access and block public blob access at the account level. Defender for Cloud raises an alert for exactly this.
**Trap:** Treating it as a purely administrative fix with no investigation of what was accessed while it was public.

### H9. What is Microsoft Sentinel, and what is a KQL analytics rule?

**Really testing:** Do you know the cloud SIEM, and its query language?
**Strong answer:** Microsoft Sentinel is a cloud-native SIEM and SOAR, built on a Log Analytics workspace. It collects logs through data connectors, runs analytics rules written in KQL (Kusto Query Language) to raise incidents, and can trigger automated responses through Logic Apps playbooks. There are scheduled rules, near-real-time (NRT) rules for faster detection, and built-in rules from Microsoft. In an interview I would describe a rule by its logic — for example, grouping Entra sign-in failures by source IP to detect password spraying — not by reciting KQL syntax from memory.
**Trap:** Calling Sentinel "Azure's Splunk" with no detail, or confusing playbooks with Azure Functions.

### H10. How would you detect password spraying in Entra ID?

**Really testing:** Can you apply a known pattern to a cloud log?
**Strong answer:** I would use the Entra sign-in logs: group failed sign-ins by source IP, count the distinct usernames, and look for many accounts with few failures each — that is spraying, not brute force. The error code 50126 (invalid credentials) is the signal. A success from the same IP after the failures is the escalation point. I would also check the user agent and whether the source is a VPN or anonymiser, and whether the accounts targeted are privileged. (Pack: Microsoft Entra ID.)
**Trap:** Counting failures per account — that finds brute force against one account, and misses spraying entirely.

---

## Group I — Scenario questions (10)

Answer these with the triage method from 03: validate, scope, correlate, decide, escalate. Each entry gives the scenario, the strong answer shape, and the trap.

### I1. Multiple failed logins followed by a success — investigate.

**Really testing:** The most common scenario in Tier 1 interviews.
**Strong answer:** Group the failures by source IP: if one IP failed against many accounts, it is password spraying (T1110.003); if it failed many times against one account, it is brute force (T1110.001). Then check the success: same IP, what account, what logon type, and what the account did next. If the success is real and the source is untrusted, escalate as a likely account compromise — disable or reset the account, revoke sessions — and check whether the same IP appears on other hosts. If the failures are from a known internal scanner, document it as benign and suggest tuning.
**Trap:** Closing it because the success was "only one login", or treating the failures alone as the finding without checking for the success.

### I2. A user reports a phishing email. Walk me through it.

**Really testing:** The full phishing workflow, end to end.
**Strong answer:** First, check the headers: sender vs reply-to, SPF/DKIM/DMARC results, and whether the domain is a lookalike. Then check the content safely — do not click the link or open the attachment; detonate it in a sandbox or check the URL reputation. Then scope it: who else received the same email, who clicked, who entered credentials. If anyone entered credentials, reset the password, revoke sessions, check for inbox rules and OAuth consents the attacker may have created, and block the sender and domain. Finally, tell the reporting user what happened — reporting is the behaviour you want to encourage.
**Trap:** Deleting the email and closing the ticket without scoping who else got it, or clicking the link "to check".

### I3. A user signed in from two countries within an hour, and both passed MFA. Investigate.

**Really testing:** Do you know MFA does not clear impossible travel?
**Strong answer:** Check the IP owners first — one may be a VPN exit node or corporate egress. Check device compliance, user agent, and what was accessed in each session. An MFA pass does not clear it: session-token theft after adversary-in-the-middle phishing bypasses MFA. If the second sign-in is not the user, revoke sessions, reset the password, check mailbox forwarding rules and OAuth consents, and check whether the same token or IP appears elsewhere. Escalate as a likely account compromise, not as a travel anomaly.
**Trap:** "It passed MFA, so it must be the user." (See H4.)

### I4. EDR flags Excel launching PowerShell, which connects to an unfamiliar IP. What do you do?

**Really testing:** Living-off-the-land investigation.
**Strong answer:** Treat it as high priority: Excel launching PowerShell is a classic malicious pattern (T1204.002, malicious file, plus T1059.001). I would look at the full PowerShell command line, the network connection (Sysmon Event ID 3), and what files were created. I would isolate the host, check the email or download that delivered the document, and check whether other hosts show the same pattern. I would not wait to see what the PowerShell does next — by then it may have downloaded its payload.
**Trap:** "I would monitor it to see what happens" — or closing it because Excel and PowerShell are both legitimate programs.

### I5. A user uploaded 2.3 GB to personal cloud storage outside working hours. What do you do?

**Really testing:** Exfiltration judgement — is it theft, or is it work?
**Strong answer:** I would check the baseline first: does this user normally upload large files, and is personal cloud storage ever legitimate here? Then I would check what was uploaded — was it sensitive data, and was it accessed just before the upload? — and whether the destination is a known personal account or a new one. A large out-of-hours upload of sensitive data to a personal account is an escalation, not a question to ask the user first: escalate to Tier 2 with the timeline and the data classification, and let them decide on user contact. Do not accuse the user in the ticket — state facts.
**Trap:** Confronting the user before investigating, or dismissing it because "uploading files is normal".

### I6. Ransomware is found on one server. What are your first steps?

**Really testing:** Same as F3, asked as a scenario. (See F3.)
**Strong answer:** Isolate the server immediately so encryption cannot spread, and do not turn it off — that loses memory evidence. Escalate as a critical incident with the exact time it was found. Check the SIEM and EDR for the same ransomware on other hosts, preserve the ransom note and a sample of encrypted files, and do not delete anything. Wider decisions — backups, recovery, communication — belong to the incident lead.
**Trap:** Reimaging the server, trying to decrypt files, or investigating quietly before escalating.

### I7. A firewall alert shows a host scanning the internal network. Investigate.

**Really testing:** Can you tell a scan from normal traffic, and spot lateral movement?
**Strong answer:** I would check the pattern: is it one host probing many ports on one machine (port scan) or one port across many machines (host sweep)? Then I would check the host itself — is it a known scanner, a vulnerability assessment tool, or a user workstation? A scan from a user workstation is suspicious; a scan from the security team's scanner is expected. I would check what the host did before the scan — a suspicious logon or a new process just before it changes the picture completely — and if the scan is followed by successful connections, escalate as possible lateral movement.
**Trap:** Calling any blocked connection a scan, or ignoring an internal scan because "it is inside the network".

### I8. A new service appears on a server overnight. What do you check?

**Really testing:** Persistence investigation.
**Strong answer:** I would check Event ID 4697 (Security log, names the installer) and 7045 (System log, always on but does not reliably name the installer), then what the service runs — the binary path, the account it runs as, and whether the binary is signed and known. I would check when it was created and what happened just before: a logon, a download, a process creation. A service running a file from a temporary folder, as SYSTEM, created after a suspicious logon, is an escalation. A service from a known software deployment is a ticket note, not an incident.
**Trap:** Treating every new service as malicious, or checking only one of the two event IDs.

### I9. The SIEM shows a spike in DNS queries from one host to a single domain. What do you do?

**Really testing:** DNS tunnelling detection.
**Strong answer:** I would look at the queries themselves: are the subdomain names long and random-looking, is the volume far above the host's baseline, and is the domain newly registered or rarely seen? I would check the process making the queries (Sysmon Event ID 22) and whether the host shows other signs of compromise. Long, encoded subdomains at high volume to one domain is the DNS tunnelling pattern (T1071.004). If it matches, I would isolate the host and escalate, and check whether other hosts query the same domain.
**Trap:** Blocking the domain and closing the ticket without finding the process, or dismissing it because DNS is normal traffic.

### I10. You are the only analyst on shift, the queue is flooded, and a critical alert fires. What do you do?

**Really testing:** Prioritisation and communication under pressure.
**Strong answer:** I would work the critical alert first — severity and asset first, not arrival order — and tell the shift lead (or the on-call) immediately that the queue is flooded and a critical alert is being worked, so they can get help. I would not silently work through the queue in order while a critical alert waits. I would document what I deferred and why, and hand over the flooded queue explicitly at shift change, with the critical case at the top. Staying calm, stating the priority out loud, and asking for help early is the right answer.
**Trap:** "I would work faster" — or working the queue in order while the critical alert sits unacknowledged inside its SLA.
