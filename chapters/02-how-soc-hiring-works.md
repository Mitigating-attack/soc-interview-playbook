# 02 — How SOC Hiring Actually Works

> Part 2 of the SOC Interview Playbook. Read this before the Q&A: it explains what each round is testing, so you can aim your answers at the right thing.

## The tiers, and what each one is tested on

SOCs organise analysts into **tiers** — a ladder of experience and responsibility. The names vary between companies (L1/L2/L3, Tier 1/2/3, Analyst I/II/III), but the shape is almost always the same. The Fundamentals series (Guide 01) explains the structure in full; this chapter is about what each tier is *tested on* in hiring.

| Tier | The job | What the interview tests |
|------|---------|--------------------------|
| **Tier 1 (L1)** — Triage Analyst | Works the alert queue, first check on each alert, closes false positives, escalates the real ones. | Triage method, speed with care, knowing when to escalate, basic Windows/Linux/network knowledge, clear writing. This is where most analysts start, and this playbook is aimed here. |
| **Tier 2 (L2)** — Incident Analyst | Takes escalated cases, investigates properly: timeline, affected systems, scope. Contains threats and writes the incident record. | Correlation and pivoting, scoping beyond one host, incident reports, containment judgement, deeper OS and network knowledge. |
| **Tier 3 (L3)** — Senior / Hunter / Engineer | Hunts for hidden threats, does forensics, builds and tunes detection rules, handles the most serious incidents, mentors L1 and L2. | Threat hunting hypotheses, detection engineering, ambiguous cases with incomplete evidence, mentoring and communication. |

A Tier 1 interview does not expect Tier 3 answers. Saying "I would escalate this to Tier 2 with a clear timeline and my evidence so far" is a *correct* Tier 1 answer, not a weak one. Interviewers penalise candidates who pretend to be Tier 3 and then cannot explain the basics — for example, candidates who talk about advanced hunting but cannot explain DNS or the TCP three-way handshake. That gap is cited as one of the most common technical failures.

Neighbouring roles you may see in job adverts: Threat Hunter, Incident Responder, Detection Engineer, Threat Intelligence Analyst, SOC Manager. They are not tiers, but parts of the wider team. In a small company one person may wear several of these hats; in a large one each is a separate job.

## The interview process, round by round

Most SOC hiring in 2025–2026 runs in **three to four rounds**, over roughly two to four weeks. A real account from January 2026 took about three weeks: HR screen, a 60-minute technical video call with log snippets, a take-home exercise, and a 90-minute panel. Expect something similar.

### Round 1 — Recruiter / HR screen (20–30 minutes)

**What it is:** A short call with a recruiter, not a technical interviewer.

**What they are testing:** Shift availability, motivation, and basic fit. SOCs run 24/7, and shift availability filters hard here — nights, weekends, and holidays are part of the job, and saying you cannot work them is a legitimate reason to be screened out. They will also ask about background checks or clearance where the role needs it, salary expectations, and "Why a SOC? Why us?"

**How to handle it:** Have a short, honest answer for why a SOC (not "I love cybersecurity" — everyone says that; say what specifically draws you: triage, investigation, the shift rhythm, a lab project that hooked you). Confirm you understand the shift pattern. Do not bluff about tools here; it will be tested later.

### Round 2 — Technical screen (45–60 minutes)

**What it is:** A video call with a SOC lead or senior analyst. Fundamentals plus triage method plus Windows, network, and incident-response basics.

**What they are testing:** Can you think in order, name real evidence, and make a call? Expect "walk me through how you triage this alert", a Windows log question, a networking fundamental (TCP vs UDP, DNS, the three-way handshake), and an incident-response lifecycle question. Some interviewers show you a log snippet and ask what you see.

**How to handle it:** Think out loud, using the three-sentence shape from 01: what you would check first and why, what the evidence would tell you, your verdict and next step. Name exact log sources and fields — "Event ID 4625 grouped by source IP" beats "check the logs". If you do not know something, say so and say how you would find out.

### Round 3 — Practical exercise (45–90 minutes, sometimes take-home)

**What it is:** The round that decides most Tier 1 hires. You triage raw logs or alerts, build a timeline, write a SIEM query (Splunk SPL, Sentinel KQL, or Elastic), decide true or false positive, and write ticket or handover notes. Sometimes this is live on a call; sometimes it is a take-home (for example, sanitised firewall and authentication logs in a CSV file, with a two-page incident report and a suggested detection rule). Some teams use a Wireshark packet capture instead.

**What they are testing:** Whether you can do the job, not just talk about it. The exercise is usually deliberately ordinary — a noisy alert, a borderline case — because ordinary is what the job is. They watch for: do you validate the alert before acting, do you scope beyond one host, do you write down what you checked, and do you escalate cleanly when the evidence is not enough?

**How to handle it:** Work through the five scenarios in 05 with a timer before your interview. In the exercise itself, narrate your method as you go, write down your timeline and verdict with a confidence level, and do not jump to "block the IP" or "reimage the machine" before you have evidence. Closing as a false positive on the strength of one clean reputation lookup is a classic failure; so is disabling a noisy rule instead of tuning it narrowly.

### Round 4 — Manager / team panel (30–45 minutes)

**What it is:** A conversation with the SOC manager and sometimes future teammates. Less technical, more judgement and teamwork.

**What they are testing:** Escalation judgement, documentation quality, how you handle pressure and a flooded queue, how you explain incidents to non-technical people, and whether you will be reliable on shift. Expect behavioural questions in STAR format (Situation, Task, Action, Result): a time you found a security issue, escalated something that turned out to be nothing, missed something, or handled a difficult handover.

**How to handle it:** Prepare two or three real stories — from a lab, a previous job, or study — with specific detail: what happened, what you did, what the result was, what you changed afterwards. Vague answers ("I alerted my manager") score badly. A story about a wrong escalation, honestly told, scores better than a claim that you have never been wrong.

Some teams add a whiteboard step: sketch a network topology, or map an attack chain to MITRE ATT&CK. If that appears, keep it simple and label every step.

## What interviewers are really listening for

Across all rounds, interviewers consistently reward the same things and penalise the same things. This list is drawn from 2025–2026 hiring guides and practitioner write-ups.

**Rewarded:**

- Structured thinking out loud, with an explicit framework. "Validate, scope, correlate, decide, escalate" is one such framework; any clear order beats no order.
- Naming the exact log source and field. "4625 grouped by source IP" beats "check the logs".
- Stating your decision criteria and what would change your mind.
- Giving a verdict **with a confidence level** and a timestamped timeline.
- Scoping beyond the single alert or host — does the same indicator appear elsewhere?
- Using asset and business context in severity calls (a domain controller matters more than a test laptop).
- Clear ticket notes: what fired, what was checked, what was found, what was done, conclusion, timestamps, exact artefacts.
- Honest stories about a wrong call and what changed afterwards.
- Depth on two tools over a list of twelve.
- Asking clarifying questions before acting.

**Penalised:**

- Reciting textbook definitions with no application.
- Jumping to "block the IP" or "reimage the machine" without context or evidence. Reimaging first destroys evidence; isolate first, scope, then eradicate.
- Closing as a false positive on one clean reputation result.
- Listing many tools you cannot discuss in any depth.
- Confusing incident-response phases — especially containment vs eradication.
- Disabling a noisy rule instead of tuning it narrowly.
- Saying "I have never been wrong".
- Claiming that a sign-in that passed MFA must be legitimate (it is not — session-token theft after adversary-in-the-middle phishing bypasses MFA without failing it).
- Treating indicators of compromise (IOCs) as the whole detection strategy. IOCs rotate fast; behaviour-based detection lasts.
- Vague behavioural answers with no STAR detail.
- Not knowing the basics: DNS, the TCP handshake, TCP vs UDP. Cited as the most common technical failure.

**A 2026 shift to know about:** keyword-stuffed CVs and tool laundry lists are now treated as a red flag, and AI/SOAR tools now do first-pass enrichment in many SOCs. Interviewers increasingly test whether you can read raw telemetry and verify an automated summary under time pressure, rather than whether you can repeat it.

## How interviews differ by employer

- **MSSP (Managed Security Service Provider) SOCs** often test multi-tenant context, SLA discipline, and playbook following, and may focus on one stack — commonly Microsoft Sentinel with Defender and Entra ID. Expect Sentinel/KQL questions and questions about handling many customers' alerts.
- **In-house enterprise SOCs** often test business context more: asset criticality, change control, and explaining risk to non-technical stakeholders.
- **Smaller SOCs** may expect broader knowledge, since one person covers more ground; they also value honesty about limits, because there is no large Tier 2 team behind you.

None of this changes the core preparation. The triage method, the evidence-naming habit, and the written record are the same everywhere.

## Salary, shifts, and expectations — what to ask

You are allowed to ask questions, and good questions signal that you understand the job. Useful ones: What does the alert queue look like on a normal shift? What SIEM and EDR does the team use? How is handover done? What does the first 90 days look like for a new Tier 1 analyst? How are false positives and tuning handled — is there time set aside for it? What is the on-call or shift pattern, exactly?

Do not ask about salary in the technical rounds unless the interviewer raises it; the HR screen is the right place.
