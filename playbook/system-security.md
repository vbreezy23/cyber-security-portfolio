---
layout: default
title: System Security
---
# 🖥️ System Security

**Focus:** Operating systems, virtualization, hardening, and logging.

<!--
  STUDENT: Do not delete or rename this page.
  Add artifacts below the "Artifacts" heading using the Artifact Template.
  Newest artifacts go at the top. Delete the "No artifacts yet" line after adding your first one.
-->

## Artifacts

### Log Source Triage Procedure: Choosing and Filtering Evidence in Splunk

**Course:** CYBR-2102 — Cisco CCNA Security (Splunk / Frothly scenario work)  
**Semester:** Autumn 2026  
**Knowledge Area:** System Security  
**Crosscutting Concepts:** Integrity, Risk, Adversarial Thinking, Systems Thinking, Responsible AI  
**Skills Demonstrated:** Scoping an investigation, selecting log sources, inspecting fields, writing and explaining Splunk searches, documenting uncertainty, deciding when to corroborate or escalate, disclosing AI use

#### Overview
This artifact is a short, repeatable procedure for turning a vague security question into a scoped log search whose results can be explained honestly. It matters because a filter that is too broad buries the signal, and one that is too narrow can quietly hide it.

**Intended reader:** A new SOC analyst or junior security student who can read basic Splunk searches but has not yet built their own triage habits.

**Analyst question the procedure helps answer:** "Which log source should I query first, with what time scope and filters, and how confident can I be in what the results show?"

#### What I Did
**1. Log source comparison (examples only)**

| Source type | Example source | Useful information | One limitation |
|---|---|---|---|
| Authentication | Windows Security logon events (e.g., success/failure events) | Account name, result, logon type, source host or IP, timestamp | Shows who authenticated, not what they did afterward |
| Endpoint | Process creation / Sysmon-style events | Process name, parent process, command line, host, user | Only covers hosts with the agent installed and configured; logging gaps are invisible |
| Network/cloud | Firewall, DNS, or cloud audit logs (e.g., sign-in or API activity) | Source/destination, ports, domains queried, API actions, region | Often lacks user or process context; encrypted traffic hides content |

**2. Ordered procedure**

1. **Define the question and time scope.** Write one sentence ("Did account X sign in from an unusual place between A and B?"). Set an explicit start and end time rather than "All time". Note the time zone, since logs may use UTC.
2. **Choose data.** Pick the source type from the table that most directly answers the question. Name the index and sourcetype, and say why you did not start elsewhere.
3. **Inspect fields.** Before filtering, look at a small sample. Check which fields exist, whether they are populated, and how values are spelled (for example, `user` vs `Account_Name`).
4. **Explain filters and transformations.** For each filter, write one line: what it keeps, what it removes, and what could be wrongly removed. Do the same for each `stats`, `table`, or `sort` step.
5. **Record observations and uncertainty.** Separate "what the data shows" from "what I think it means." List gaps: missing hosts, odd timestamps, null fields, unexecuted queries.
6. **Identify corroboration or escalation.** Name a second source that should agree if your reading is right. Escalate when the evidence suggests active compromise, affects a privileged account, or you cannot rule it out with the data you have.

**3. Illustrative example — INVENTED TRAINING DATA (not a real investigation)**

Question: "Were there repeated failed sign-ins for the made-up account `trainee01` on the made-up host `LAB-HOST-1` during a 1-hour window?" The 10 fake events below were written by me for this exercise.

| Time (fake) | Account | Result | Source IP (fake, documentation range) |
|---|---|---|---|
| 10:01 | trainee01 | failure | 192.0.2.10 |
| 10:02 | trainee01 | failure | 192.0.2.10 |
| 10:03 | trainee01 | failure | 192.0.2.10 |
| 10:04 | trainee01 | success | 192.0.2.10 |
| 10:20 | trainee02 | failure | 198.51.100.7 |
| 10:22 | trainee02 | failure | 198.51.100.7 |
| 10:30 | trainee03 | failure | 203.0.113.5 |
| 10:41 | trainee03 | success | 203.0.113.5 |
| 10:50 | svc-backup | failure | 192.0.2.99 |
| 10:55 | svc-backup | failure | 192.0.2.99 |

| Filter | Rows kept | What it suggests | Risk in interpretation |
|---|---|---|---|
| Broad: `result=failure` | 8 | Several failures across 4 accounts; looks noisy | Mixes normal typos with possible attacks |
| Narrow: `result=failure account=trainee01` | 3 | Three quick failures from one IP | Hides the success at 10:04, which could mean a guessed password or an ordinary retry |
| Right-sized: `account=trainee01` (any result), 10:00–10:10 | 4 | Three failures then a success from the same IP in 3 minutes | Pattern fits password guessing or a forgetful user; the data alone cannot tell which |

Conclusion for the exercise: the narrow filter alone would miss the success event, so the broad-then-narrow approach with both results visible is safer. Corroborate with a second source (for example, endpoint activity after 10:04) before escalating. Because this is fake data, it supports no real-world claim.

Example search shape (manual fixture check only; not executed in a live Splunk instance):

```
index=training_auth account=trainee01 earliest="12/01/2026:10:00:00" latest="12/01/2026:10:10:00"
| table _time account result src_ip
| sort _time
```

**4. Method diagram**

```
Question + time scope -> Choose source -> Inspect fields -> Filter (explain each)
        -> Record observations + uncertainty -> Corroborate or escalate
```

**Sources that informed the method (vendor documentation):**

- Splunk, [Specify time modifiers in your search](https://help.splunk.com/en/splunk-cloud-platform/search/search-manual/10.7/specify-time-ranges/specify-time-modifiers-in-your-search): informed step 1 (explicit `earliest` / `latest`).
- Splunk, [search command: Overview and syntax](https://help.splunk.com/en/splunk-enterprise/search/spl2-search-reference/search-command/search-command-overview-and-syntax): informed steps 2 and 4 (filtering by host, source, sourcetype, and terms).
- Splunk, [stats command: Overview, syntax, and usage](https://help.splunk.com/en/splunk-enterprise/search/spl2-search-reference/stats-command/stats-command-overview-syntax-and-usage): informed step 4 (explaining transformations that summarize events).
- Splunk, [CLI search syntax](https://help.splunk.com/en/splunk-cloud-platform/search/search-reference/10.6/search-in-the-cli/syntax-for-searches-in-the-cli): notes that a CLI search defaults to All Time, which supports setting a time scope on purpose.

#### Evidence
- Sanitized procedure, source table, and invented-data example above.
- Completion and score screenshots are kept in Blackboard, not in this repository.

#### AI Use & Verification
- **Tool / date:** Perplexity Computer, December 9, 2026
- **Purpose:** Draft the procedure outline, source table, and invented example structure, and format them for the playbook template.
- **Check 1:** Compared the time-modifier, search-command, and stats descriptions against the Splunk documentation linked above.
- **Check 2:** Manually counted the rows each filter keeps in the invented 10-row table (a manual fixture check, not a live query).
- **Corrections:** The count check found the broad filter keeps 8 failure rows, not 7. I corrected the table.
- **Execution status:** The example search was not run in a live Splunk instance. Only the manual fixture check was done.
- **Final analyst judgment:** The invented data only demonstrates how filter width changes interpretation. It supports no real-world conclusion, and a real case would need a second source before escalation.
- Full prompt and response records are kept private in Blackboard.

#### What I Learned
A filter is a claim about what does not matter. The same data can point to different conclusions depending on how wide the filter is. Time scope and time zone change results, and "no results" can mean no activity or no logging. Writing down uncertainty and a second source to check makes the reasoning easier to trust.

#### Cybersecurity Connection
Attackers rely on defenders missing evidence. Password guessing, lateral movement, and cloud API abuse each leave traces in different sources, and narrow filters or short time windows can hide them. Choosing sources deliberately and recording uncertainty supports the integrity of the investigation and the risk decision that follows from it.

#### Professional Connection
SOC analysts, incident responders, and threat hunters scope searches, justify filters, and decide on escalation daily. Written triage notes also let a teammate or auditor reproduce and check the reasoning.

**Change made after feedback:** After a verification check on my invented example, I corrected the broad-filter row count from 7 to 8 and added a note that the search was only a manual fixture check, so the table matches the data.
