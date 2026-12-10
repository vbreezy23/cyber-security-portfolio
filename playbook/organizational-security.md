---
layout: default
title: Organizational Security
---
# 🏢 Organizational Security

**Focus:** Governance, risk, policy, roles, incident response, and professional communication.

## Artifacts

### Training Case: Incident Workflow and Shift Handoff for a Vulnerable Web Server (Tabletop Exercise)

**Course:** CYBR-2102 — Cisco CCNA Security  
**Semester:** Autumn 2026  
**Knowledge Area:** Organizational Security  
**Crosscutting Concepts:** Confidentiality, Integrity, Availability, Risk, Systems Thinking, Responsible AI  
**Skills Demonstrated:** Designing an incident workflow, assigning roles, writing a handoff note, linking governance controls to evidence, disclosing AI use

#### Overview
This artifact is a short incident workflow and handoff note that a small security team could use. It is a **tabletop training exercise** with invented details. It is not a real incident, and I had no service-learning client and performed no production response.

**Intended reader:** A new analyst who joins a shift and needs to know who owns each step and what to pass on.

#### What I Did
**1. Training scenario (invented)**

Invented ticket TS-001: a web server flags a suspicious process. The pattern is modeled on [CISA advisory AA23-074A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-074a), where a federal agency scanner had the right plugin but missed vulnerable Telerik software installed in an unusual file path. The scenario facts below are made up and are kept separate from that advisory.

**2. Workflow and owners**

| Phase | Owner | Key action | Handoff output |
|---|---|---|---|
| Detect | Tier 1 analyst | Confirm alert, collect timestamps and source IP | Ticket with raw alert |
| Triage | Tier 2 analyst | Set severity and list affected assets | Scope note |
| Contain | Incident lead | Isolate server and preserve logs | Containment record |
| Eradicate / Recover | System administrator | Patch, rebuild, and validate | Change record |
| Review | Incident lead | Find root cause and update controls | After-action report |

**3. Shift handoff note (SBAR, invented example)**

| Field | Entry |
|---|---|
| Situation | Training ticket TS-001: web server flagged for a suspicious process. Status: contained. |
| Background | Server runs an outdated UI component. Logs preserved. |
| Assessment | Likely exploitation. No evidence of spread yet. Confidence: medium. |
| Recommendation / open items | Next shift: confirm patch, review outbound traffic, update ticket, notify manager. |

**4. Governance links from a second, separate advisory**

CISA/FBI advisory AA21-131A on DarkSide ransomware recommends regularly testing manual controls, keeping backups that are isolated from network connections, requiring multi-factor authentication, and training users with simulated phishing ([CISA AA21-131A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-131a)). These are organizational decisions: someone must own, fund, and test them. The two advisories are unrelated cases and are not combined into one story.

**5. Method diagram**

```
Detect -> Triage -> Contain -> Eradicate -> Recover -> Review
   each step: named owner + written handoff output
```

#### Evidence
- Public advisories linked above. The workflow and handoff note are my own invented training material.
- Private notes are kept outside this repository.

#### AI Use & Verification
- **Tool / date:** Perplexity Computer, December 10, 2026
- **Purpose:** Draft the workflow table, handoff note, and formatting for the playbook template.
- **Check 1:** Compared the statements about the Telerik advisory (AA23-074A) and the DarkSide advisory (AA21-131A) against the advisory text linked above.
- **Corrections:** I labeled all scenario details as invented and kept the two advisories separate.
- **Execution status:** The workflow was not run in a real environment or tool.
- **Final analyst judgment:** This is a tabletop template. It supports no claim about a real incident.

#### What I Learned
A good handoff names an owner, states what is known and unknown, and lists the next step. Technical controls only help if the organization assigns someone to test them.

#### Cybersecurity Connection
Attackers use gaps between people and processes as well as software gaps. Clear roles and documented handoffs reduce delay in containment and protect Availability and Integrity.

#### Professional Connection
SOC analysts, incident responders, and security managers use workflows and handoff notes every shift, and auditors review them.

