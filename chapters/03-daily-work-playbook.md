# 03 — Daily-Work Playbook

> Part 3 of the SOC Interview Playbook. This is the part most candidates skip — and the part that separates a good interview answer from a textbook answer. Learn this before you memorise any Q&A.

## Triage in 15 minutes

Triage is the SOC's most important skill: sorting alerts quickly into real threat, false alarm, or something to watch and come back to. Most alerts are noise. Your job is to find the few that matter, fast, without missing one.

A useful framework, used by many SOCs, is **Validate → Scope → Correlate → Decide → Escalate**. The names vary; the order does not.

### Minute 0–2: Validate the alert itself

Before you investigate the user or the host, check whether the alert is even sound.

- **What rule fired, and what exactly did it match?** Read the rule logic, not just the alert title. A rule that fires on a single failed logon is different from one that fires on fifty.
- **Is the data behind it real?** Check the raw log, not only the SIEM's summary. A parsing error, a duplicated feed, or a clock problem can create alerts out of nothing.
- **Is this a known noisy rule?** Check the ticket history: has this rule fired 40 times this week with no true positives? That does not make this one a false positive — but it changes how much weight you give the alert on its own.

Trap to avoid: treating the alert title as the finding. The title is a claim. Your job is to test it.

### Minute 2–5: Scope — who, what, where

- **Who is the user?** A service account, an administrator, a new joiner, a leaver? Is the account privileged? Has it been active recently, or dormant?
- **What is the host?** A domain controller matters more than a test laptop. A server that holds customer data matters more than a print server. Check asset criticality before you decide severity.
- **What is the baseline?** Does this user normally log in at this time, from this place, to this system? Does this host normally run this process? "Unusual" only means something against a baseline.

### Minute 5–10: Correlate and enrich

- **Same indicator elsewhere?** Search the SIEM for the same IP address, hash, domain, or username across other hosts and users. One hit is an alert; five hits is a pattern.
- **Reputation and threat intelligence:** check the IP, domain, or hash against threat intelligence. A clean result does not clear the alert — it only means that source has not seen it. A malicious result strengthens it but does not prove compromise on its own.
- **Build a short timeline:** what happened before and after the alert, on the same host and account, in time order. A failed logon followed by a success, followed by a new scheduled task, is a story. Any one of those events alone is not.
- **Check the neighbouring evidence:** EDR process data, firewall logs, proxy logs, email gateway records. One log source is a claim; two independent sources agreeing is evidence.

### Minute 10–13: Decide

Give a verdict with a confidence level:

- **True positive — confirmed malicious.** Evidence shows attacker activity. Contain or escalate immediately.
- **True positive — benign.** The activity really happened and matches the rule, but it is legitimate (for example, a vulnerability scanner doing a scheduled scan). Document why, and consider tuning the rule so it does not fire again.
- **False positive.** The rule fired, but the underlying activity did not happen as the rule assumed (for example, a parsing error). Document the cause and raise a tuning suggestion.
- **Inconclusive.** The evidence is not enough to decide. Say so, say what is missing, and either gather it or escalate — do not guess. "Inconclusive, escalated" is a good outcome. "Inconclusive, closed" is not.

Write down what would change your mind. ("If the same IP appears on a second host, escalate to high.") That sentence is what makes your ticket useful to the next person.

### Minute 13–15: Act and record

- **Close, monitor, or escalate** — see the workflow below.
- **Write the ticket now**, while the evidence is in front of you. A ticket written an hour later from memory is worse in every way. See the ticket checklist at the end of this chapter.

If you cannot finish in 15 minutes, that is information, not failure: note where you got stuck, what you still need, and escalate or hand over with that note attached. A Tier 1 analyst is not expected to solve everything in 15 minutes. They are expected to know when 15 minutes is enough to decide, and when it is not.

## Alert → incident workflow

An **alert** is a notification that a rule matched. An **event** is something that happened in a log. An **incident** is a confirmed security issue that needs a coordinated response. Not every alert becomes an incident — most do not. The workflow below is the standard shape; the exact names of the steps vary by organisation.

```
Alert fires
  → Triage (this chapter)
    → False positive / benign → close with notes + tuning suggestion
    → Needs watching → monitor, set a review time, document why
    → True positive, limited scope → contain, escalate to Tier 2
    → True positive, serious scope → escalate immediately, start incident process
Incident declared (by Tier 2 / incident lead, not by Tier 1 alone)
  → Containment → Eradication → Recovery → Lessons learned
```

### The incident-response phases

The standard lifecycle, from NIST SP 800-61 Rev. 3 and the SANS model, is: **Preparation → Detection & Analysis → Containment → Eradication → Recovery → Post-Incident Activity (lessons learned).**

Two distinctions interviewers test constantly:

- **Containment vs eradication.** Containment stops the damage from spreading *now* — isolate the host, disable the account, block the address, revoke the session. Eradication removes the cause — delete the malware and persistence, close the vulnerability, remove the attacker's access. Containment comes first. Eradicating before you have contained and scoped the incident lets the attacker come back through the access you have not found yet.
- **Who declares an incident.** A Tier 1 analyst escalates a suspected incident; the incident is *declared* by Tier 2 or the incident lead against the organisation's criteria. Saying "I would declare an incident" as a Tier 1 candidate is a small but telling mistake — the right phrase is "I would escalate as a suspected incident".

### What to do first when something is clearly bad

If the evidence already shows compromise — for example, an EDR alert for LSASS memory access followed by a new service on a domain controller — do not keep investigating before acting. The order is: **isolate, preserve, escalate**. Isolate the host (through EDR, not by pulling the power — that loses memory evidence), preserve what you need (do not reimage the host first; reimaging destroys evidence), and escalate with a short, factual note. You can keep investigating after containment; you cannot recover evidence you destroyed.

## Severity and priority

Severity is how bad the issue is. Priority is how fast it must be handled. They are related but not the same: a high-severity issue on a test system may be lower priority than a medium-severity issue on a system that processes payments.

A common way to set severity in triage:

| Factor | Raises severity | Lowers severity |
|--------|----------------|-----------------|
| Asset | Domain controller, database with customer data, internet-facing server | Test or isolated lab system |
| Account | Administrator, service account with broad access | Standard user with no special access |
| Scope | Same indicator on several hosts or users | Single host, single user, no spread |
| Evidence | Confirmed malicious activity, known-bad indicator, data leaving the network | Single weak signal, clean reputation, matches a known legitimate pattern |
| Timing | Out-of-hours activity by an account that never works nights; activity during an active incident | Activity inside a known change window or scheduled scan |

State your severity with the reason, not just the label. "High, because this is a domain administrator account on a domain controller with a confirmed malicious process" can be challenged and corrected. "High" on its own cannot.

**Do not invent severity numbers in an interview.** If the interviewer asks what severity you would give, answer with the factors above and a provisional rating, and add that the final rating follows the organisation's matrix.

## When to escalate, contain, or close

| Action | When | Example |
|--------|------|---------|
| **Close as false positive** | The rule fired but the activity did not happen as the rule assumed, and you can say why from the evidence. | A parsing error created a "logon" that never happened. |
| **Close as benign true positive** | The activity happened and matches the rule, but it is legitimate and expected. Document why, suggest tuning. | A scheduled vulnerability scan triggered a port-scan rule. |
| **Monitor** | Suspicious but not enough evidence, and no immediate risk. Set a review time and say what would change the verdict. | One unusual logon from a new location, user confirms travel, no other signals. |
| **Escalate to Tier 2** | Real malicious activity, scope unclear, or you are out of your depth. Escalate with a timeline and evidence, not just the alert. | Password spraying followed by a successful logon. |
| **Contain now, then escalate** | Active compromise or spreading damage. Isolate the host or disable the account first, then escalate. | Ransomware encryption seen on one server; LSASS access on a domain controller. |

The escalation test interviewers apply: *if you are unsure, escalate.* A wrong escalation costs an hour. A wrong close can cost a breach. No good SOC punishes a well-documented escalation that turns out to be nothing. Say that in an interview and mean it.

## SLAs — what they are, and what not to invent

An **SLA** (Service Level Agreement) is a promised response time, agreed with the business. A typical *example* — not a universal rule — is that critical alerts must be acknowledged within 15 minutes, high-severity within 30 minutes, and medium within a few hours. The numbers vary by organisation, contract, and customer. **There is no universal SOC SLA.** In an interview, never state a specific SLA as if it applied everywhere. The strong answer is: "It depends on the organisation's SLA; in the Fundamentals series the example given is 15 minutes for critical, but I would work to whatever SLA and runbook this SOC uses."

Two measurements every SOC watches:

- **MTTD — Mean Time to Detect:** how long, on average, between an attack starting and the SOC noticing it. Shorter is better.
- **MTTR — Mean Time to Respond:** how long between noticing and containing it. Shorter is better.

## Shift handover

A SOC never closes, so analysts work in shifts — typically 8 or 12 hours, covering nights, weekends, and holidays. Handover is a formal moment: the outgoing analyst briefs the incoming one so nothing gets dropped between shifts. A good handover note has five parts:

1. **Open cases** — ticket numbers, one line each: what it is, where it stands, what is still needed.
2. **Watch items** — things that are not incidents yet but need a second look, with the trigger that would escalate them.
3. **Changes and outages** — maintenance, new rules, disabled rules, any tool that is down or degraded.
4. **Threat context** — anything in the news or threat intelligence that is relevant to this environment today.
5. **Handover questions** — anything you were unsure about, stated plainly. "I closed ticket 4412 as benign because the scan was scheduled; if it fires again outside the window, re-open it."

Write the handover as if the person reading it has just woken up and has never seen your queue. Because they probably have.

## Ticket and documentation checklist

A ticket is the SOC's memory. The next shift, the incident responder, and the auditor all depend on it. Before you close or escalate a ticket, check it against this list:

- [ ] **What fired** — rule name, alert ID, time the alert fired (with timezone).
- [ ] **What was checked** — each log source and query, with the result. "Checked 4625 for this account, 14 failures from 203.0.113.7" — not "checked the logs".
- [ ] **What was found** — facts only, in time order. A short timeline beats a paragraph.
- [ ] **What was done** — containment actions taken, with exact times and who approved them if approval was needed.
- [ ] **Verdict and confidence** — true positive / benign / false positive / inconclusive, and how sure you are.
- [ ] **What would change the verdict** — the trigger that re-opens the case.
- [ ] **Exact artefacts** — usernames, hostnames, IP addresses, hashes, file paths, ticket numbers. Copy them exactly; do not retype from memory.
- [ ] **Next step and owner** — who does what next, and by when.

If a ticket fails this checklist, it is not finished. That is true on shift, and it is a good line in an interview: interviewers reward candidates who talk about documentation as part of the job, not as paperwork after it.
