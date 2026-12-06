# 07 — 30-Day Prep Plan

> Part 7 of the SOC Interview Playbook. A week-by-week plan for the month before an interview, using free tools only. Every week ends with something true you can say in an interview.

## Principles

- **Free tools only.** Nothing in this plan costs money. If a tool asks for a card, you are in the wrong tier.
- **One true story per week.** Each week produces a specific story: something you built, something that broke, something you found. That is what interviewers ask for, and it is what this plan is for.
- **Lab safely.** Run attacks only on your own lab machines, on an isolated network. Never scan or test systems you do not own. Snapshot your virtual machines before running attack simulations so you can roll back.
- **Do not claim what you did not do.** A lab is a lab. Say so, proudly: "in my home lab" is a strong sentence.

## The free tools

| Tool | What it is | Limit to know |
|------|-----------|---------------|
| **Wazuh** | Free, open-source SIEM + endpoint monitoring (GPLv2, no volume cap). Manager, indexer, dashboard, agent with file integrity monitoring. | Needs hardware: the quickstart is 4 vCPU / 8 GB RAM / 50 GB disk for up to 25 agents. |
| **Splunk Free** | Free Splunk, for learning SPL. | **500 MB/day indexing, never expires, no alerting, single user.** Search is disabled if you go over the limit more than 3 times in 30 days. Good for learning; not a working SIEM. |
| **Zeek** | Free network security monitor (BSD). Produces structured logs: conn, dns, http, tls. | Metadata and hunting, not turnkey alerting. |
| **Suricata** | Free IDS/IPS/NSM (GPL-2.0). Signature rules, EVE JSON output. | Pair with Zeek on the same sensor; Security Onion bundles both with Elastic. |
| **Sysmon** | Free Microsoft Sysinternals utility for detailed Windows logging. | Evidence source, not a SIEM. Not open source (Sysmon for Linux is MIT-licensed). |
| **Atomic Red Team** | Free library of 1,200+ small attack tests mapped to MITRE ATT&CK, run with Invoke-AtomicRedTeam in PowerShell. | Each test takes under 5 minutes and has cleanup. Run only on owned lab VMs, snapshot first. |
| **TryHackMe** | Guided rooms including SOC Level 1 and 2 paths. | Free tier is limited; the paid tier is optional and not required for this plan. |

**Uncertain:** the exact current version numbers of Wazuh and Sysmon, and any Sentinel trial size, were not verified from vendor pages in this pass. Do not quote version numbers or trial sizes in the repo until they are checked.

## Week 1 — Foundations and the lab

**Goal:** a working lab and a triage method you can recite.

- Read the Fundamentals series guides 01–02 (what a SOC is, how a SIEM works) and this playbook's 01–03.
- Set up the lab: one Windows VM with Sysmon installed, one Linux VM (Ubuntu), and Wazuh (single-node Docker install) collecting from both. If your machine struggles, start with Splunk Free on one VM instead — but know its 500 MB/day limit.
- Write your triage method on one page: Validate → Scope → Correlate → Decide → Escalate. Stick it next to your screen.
- **Story for interviews:** "I built a two-machine lab with Wazuh and Sysmon, and the agent install failed twice before I found the [exact cause]."

**Checkpoint:** you can open the Wazuh dashboard and see authentication events from both VMs.

## Week 2 — Logs and queries

**Goal:** read raw logs and write basic queries.

- Learn the Windows Event IDs in 06 by finding each one in your own lab: generate a failed logon (4625), a successful logon (4624), a new process (4688), a scheduled task (4698).
- Learn the Linux side: failed SSH logins in `/var/log/auth.log`, `journalctl -u sshd`, `ss -tulpn`, `ps aux`.
- Write five queries in your SIEM: failed logons by source IP, successful logon after failures from the same IP, processes launched by Office applications, new scheduled tasks, and DNS queries to rare domains.
- Practise Q&A Groups A and B out loud (30 questions).
- **Story for interviews:** "I wrote a query that finds a successful logon after failures from the same IP, and tested it against logons I generated myself."

**Checkpoint:** you can explain, for any of the five queries, what it finds and what a false positive would look like.

## Week 3 — Attack, detect, investigate

**Goal:** generate a real attack in the lab and investigate it properly.

- Run three Atomic Red Team tests on your lab Windows VM (snapshot first): a scheduled-task persistence test, a PowerShell download test, and a credential-access test. Watch each one appear in Sysmon and your SIEM.
- Investigate each one using the 15-minute triage method in 03, and write a ticket for each — using the checklist in 03.
- Work through all five scenarios in 05 with a timer. Record yourself doing one.
- Practise Q&A Groups C, D, E, and F out loud (42 questions).
- **Story for interviews:** "I ran an Atomic Red Team persistence test, found it in Sysmon Event ID 1 and 4698, wrote the ticket, and tuned out the false positive from my own backup script."

**Checkpoint:** three written tickets, each with a timeline, a verdict with confidence, and a next step.

## Week 4 — Cloud, scenarios, and polish

**Goal:** cover cloud, rehearse scenarios, and prepare the interview itself.

- Study the Entra ID material: sign-in logs vs audit logs, Conditional Access, MFA fatigue and number matching, impossible travel, PIM, legacy authentication. Practise Q&A Groups G, H, and I out loud (28 questions).
- Re-do the two scenarios you found hardest in 05, and time yourself.
- Prepare your three STAR stories (02): a time you found something, a time you escalated something that turned out to be nothing, a time you made a mistake and what changed. Use lab stories — they count.
- Prepare your questions for the interviewer (02): the queue, the stack, the first 90 days, handover, tuning time.
- Do a full mock interview with a friend, or record yourself answering ten questions from 04 without notes.
- **Story for interviews:** "In my lab I investigated an impossible-travel-style sign-in pattern and learned that an MFA pass does not clear it — here is how I checked it."

**Checkpoint:** you can answer any question in 04 out loud in under two minutes, with a named log source and a verdict.

## Resume and portfolio checklist

### What to put on a CV

- **A home lab, described specifically:** what you built, what tools, what you investigated. "Built a two-VM lab with Wazuh and Sysmon; investigated Atomic Red Team tests and wrote triage tickets" is a strong line.
- **This playbook's companion work:** the SOC & SIEM Fundamentals series, if you studied it — and what you learned from it, not just that it exists.
- **Two tools in depth**, not twelve in a list. Name the two you can discuss for ten minutes.
- **A GitHub portfolio** (below) with real work in it.
- **Honest framing:** "home lab", "self-study", "volunteer" — stated plainly. Interviewers trust honest framing more than inflated titles.

### What not to claim

- Do not list tools you cannot discuss in depth. Interviewers test the list.
- Do not claim work experience you do not have, or describe lab work as employment.
- Do not claim certifications you have not earned, or "expected" dates as if they were passed.
- Do not copy a CV template full of keywords. In 2025–2026, keyword-stuffed CVs are treated as a red flag, and interviewers test whether you can read raw telemetry rather than repeat a summary.

### What to put in a GitHub portfolio

- **Your lab write-ups:** one short write-up per investigation, with the timeline, the evidence, and the verdict. Three good write-ups beat thirty empty repos.
- **Your queries:** the five queries from Week 2, with a note on what each finds and its false positives.
- **Your cheat sheet:** a personal copy of 06, annotated with what you actually saw in your lab.
- **This playbook and the Fundamentals series** as the learning record behind the portfolio — linked, not copied.
- **What not to put:** credentials, real logs from an employer, real customer data, or anything from a system you do not own. Never publish real incident data.

## After the interview

- Write down every question you were asked, the same day, while you remember them. They are your study list for the next interview.
- If you are rejected, ask for feedback — specifically, which area was weakest. Most teams will tell you, and it is the most useful information you will get.
- Keep the lab running. The next interview is easier when the lab is warm and the stories are fresh.
