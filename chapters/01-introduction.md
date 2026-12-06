# 01 — Introduction: The Mindset That Gets Hired

> Part 1 of the SOC Interview Playbook. This guide is about mindset. The tactics are in 02 and 03; the questions are in 04.

## What a SOC actually hires for

A SOC (Security Operations Centre) is the team that watches an organisation's systems around the clock and responds when something looks wrong. Most people applying for a Tier 1 job imagine the interview is a test of how many facts they know. It is not. It is a test of whether you can be trusted with a live alert queue at 3 a.m.

That changes what matters. Interviewers are asking themselves four questions about you, whatever the question on the surface:

1. **Can you think in order?** When an alert fires, do you check the right things in the right order, or do you jump to a conclusion?
2. **Do you know what you do not know?** Will you escalate when you are out of your depth, or will you guess and close a real incident as a false positive?
3. **Can you write it down clearly?** The next shift, and the incident responder after you, depend on your notes. Vague notes are a real operational risk.
4. **Can you stay calm and keep going?** Most of the queue is noise. The job is doing careful work, carefully, for the hundredth time.

Everything in this playbook is built around those four questions. A strong answer is rarely the longest answer. It is the answer that shows a method, names the evidence, states a verdict with a confidence level, and says what happens next.

## The three sentences that win interviews

Almost every strong Tier 1 answer has the same shape, whatever the topic:

1. **"Here is what I would check first, and why."** (Method, not trivia.)
2. **"Here is what the evidence would tell me."** (Named log sources and fields, not "I would check the logs.")
3. **"Here is my verdict, how sure I am, and what I would do next."** (A decision, with escalation when the evidence is not enough.)

Practise that shape until it is automatic. It works for a triage question, a Windows log question, a phishing question, and a scenario exercise. Interviewers reward it because it is exactly how a good analyst talks on shift.

Example — the difference it makes:

- *Weak:* "I would check the logs and see if it is a real attack, then block the IP if needed."
- *Strong:* "I would first check whether the alert fired on a real logon — Windows Event ID 4625 for failures, 4624 for the success — grouped by source IP. If one IP failed against many accounts and then one succeeded, that is a password-spraying pattern, so I would check the account, the source reputation, and whether the same IP appears elsewhere. If the success is real and the source is untrusted, I would escalate as a likely account compromise with medium confidence and recommend disabling the account pending Tier 2 review."

Same knowledge. Completely different interview.

## What this playbook will not do

- **It will not teach you SOC and SIEM basics from zero.** That is the job of the companion series, SOC & SIEM Fundamentals (guides 01–06 and the eight rule packs). This playbook cross-references it. If a term here is unfamiliar, look it up there first.
- **It will not give you paragraphs to memorise.** Memorised paragraphs fail the moment the interviewer changes one detail in the scenario. Every answer in 04 is short on purpose: the structure and the evidence to name, not a script.
- **It will not promise you a job.** Nobody can. What it can do is make sure you are judged on your real ability, not on nerves or on not knowing how interviews work.

## Five myths to drop before you start

**Myth 1: "I need to know every tool."**
No. Depth on two tools beats a list of twelve you cannot discuss. "I built a Wazuh lab, broke the agent install twice, and learned how to read its authentication alerts" beats "I know Splunk, QRadar, Sentinel, Elastic, Wazuh, Zeek, Suricata, and CrowdStrike" followed by silence when asked for detail.

**Myth 2: "Tier 1 is just watching a screen."**
Tier 1 is triage, and triage is judgement. You decide, dozens of times a shift, whether something is a real threat, a false alarm, or something to watch. A wrong close can miss a breach. A wrong escalation wastes a Tier 2 analyst's hour. Both matter.

**Myth 3: "I need a certification first."**
Certifications help a CV get read, but they do not pass the technical round for you. Interviewers in 2025–2026 consistently report that candidates who can read raw telemetry and explain a triage decision outperform candidates who can only name frameworks. A home lab with real investigation notes is stronger evidence than a certificate with no lab behind it.

**Myth 4: "I should never say 'I don't know'."**
The opposite is true. "I don't know, but here is how I would find out" is a strong answer. "I have never been wrong" is a red flag. Every analyst has closed something they should have escalated, or escalated something that was nothing. Interviewers want to hear what you changed afterwards.

**Myth 5: "The interview is about me proving I am technical."**
Half of it is about communication. You will have to explain an incident to a non-technical manager, hand over to a tired colleague at the end of a shift, and write a ticket a stranger can act on. The behavioural round tests exactly that. Practise explaining a technical finding in plain language, business impact first.

## How to practise with this playbook

- **Out loud, with a timer.** Read a question in 04, answer it out loud in under two minutes, then compare with the strong answer. Silent reading feels like learning; it is not.
- **With a friend or a recording.** Record yourself doing one scenario from 05. Listen for rambling, for "I would check the logs" with no named source, and for answers that end without a verdict.
- **In your lab.** The 30-day plan in 07 is built so that every week gives you a true story to tell in an interview: something you built, something that broke, something you found.
- **Write one good ticket a week.** Take a scenario from 05 and write the ticket as if a Tier 2 analyst had to pick it up cold. That single habit improves more interview answers than any amount of re-reading.

## A note on the scenarios and logs in this playbook

Every log snippet in 05 is an **illustrative example**, written to look like real logs. They are not records of real incidents, and the usernames, IP addresses, and hostnames are fictional. Real logs vary by organisation, SIEM, and configuration — the values will differ, but the investigation method is the same. Where a value is deliberately simplified (for example, a timestamp rounded for readability), the text says so.
