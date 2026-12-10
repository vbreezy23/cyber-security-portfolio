---
layout: default
title: Connection Security
---
# 🌐 Connection Security

**Focus:** Networks, protocols, remote access, segmentation, and traffic monitoring.

## Artifacts

### Training Case: Remote Access and IT/OT Segmentation in the DarkSide Pipeline Ransomware Advisory

**Course:** CYBR-2102 — Cisco CCNA Security  
**Semester:** Autumn 2026  
**Knowledge Area:** Connection Security  
**Crosscutting Concepts:** Confidentiality, Integrity, Availability, Risk, Adversarial Thinking, Systems Thinking, Responsible AI  
**Skills Demonstrated:** Reading a government advisory, mapping attacker techniques to network controls, explaining segmentation and remote-access risk, separating evidence from inference, disclosing AI use

#### Overview
This artifact analyzes a public advisory about DarkSide ransomware at a U.S. pipeline company and asks which network-level controls would have limited the damage. It is a **training case built from a public advisory**. I had no client, no access to the company's systems, and I did not perform any incident response.

**Intended reader:** A junior network or security student who knows basic networking terms but has not yet read an incident advisory.

#### What I Did
**1. What the advisory says (evidence)**

According to CISA and FBI Advisory AA21-131A, DarkSide ransomware was deployed against the pipeline company's IT network. The company reported that it proactively disconnected certain OT systems for safety, and CISA stated there was no indication the actor moved laterally into OT. DarkSide is ransomware-as-a-service. Actors were previously observed gaining access through phishing and by exploiting remotely accessible accounts and systems, including Virtual Desktop Infrastructure, and using RDP for persistence. They used TOR for command and control and, in some cases, Cobalt Strike.

**2. Technique-to-network-control table**

| ATT&CK technique (from the advisory) | What it means for the network | Control the advisory points toward |
|---|---|---|
| Phishing (T1566) | Malicious email reaches users | Spam filtering; block executable attachments |
| Exploit Public-Facing Application (T1190) and External Remote Services (T1133) | Internet-exposed remote access is an entry point | Multi-factor authentication for remote access |
| Remote Desktop Protocol for persistence | Attacker keeps a remote foothold | Limit and monitor remote access paths |
| Multi-hop proxy / TOR for command and control (T1090.003) | Hidden outbound traffic | Monitor or block inbound connections from Tor exit nodes where not expected; filter ingress and egress traffic with known malicious IP addresses |
| IT/OT boundary | OT was shut down as a precaution even though lateral movement was not indicated | Robust segmentation between IT and OT networks |

**3. Reasoning (my analysis, not a claim about the company)**

Segmentation matters for availability, not only for blocking an attacker. If IT and OT are cleanly separated and manual controls are tested, an IT incident is less likely to force a business shutdown. I cannot tell from the advisory how the company's network was actually built, so this is a lesson from the training case, not a finding about the company.

**4. Method diagram**

```
Read advisory -> List attacker techniques -> Map each to a network control
      -> Separate evidence from inference -> State what is unknown
```

**Source:** [CISA/FBI AA21-131A, DarkSide Ransomware: Best Practices for Preventing Business Disruption from Ransomware Attacks](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-131a).

#### Evidence
- Public advisory linked above, with the table built from its technical details and mitigations.
- Private notes and saved copies are kept outside this repository.

#### AI Use & Verification
- **Tool / date:** Perplexity Computer, December 10, 2026
- **Purpose:** Draft the structure, summary, and technique table from the advisory and format them for the playbook template.
- **Check 1:** Compared the summary, techniques, and mitigations against the text of CISA advisory AA21-131A linked above.
- **Corrections:** I limited the claims to what the advisory states about the company (IT affected, OT proactively disconnected, no indication of lateral movement to OT) and added the note that I do not know the real network design.
- **Execution status:** No lab or live network was tested for this artifact.
- **Final analyst judgment:** This is a training analysis only. It supports no claim about the company beyond the advisory.

#### What I Learned
Network controls protect availability as well as secrecy. The same technique, such as remote access abuse, can be handled by several controls (MFA, monitoring, segmentation), and I should say which part of the advisory supports each one.

#### Cybersecurity Connection
Attackers look for exposed remote access and weak boundaries. Defenders reduce risk with MFA, filtering, egress monitoring, and segmentation, which connects to Confidentiality, Integrity, and Availability.

#### Professional Connection
Network security analysts, SOC analysts, and OT/ICS security staff read advisories like this one to decide which network controls to verify first.

