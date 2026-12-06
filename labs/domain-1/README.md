# Part 2: Domain 1 labs (Security Operations)

Part 1 was building the lab. Part 2 is using it. Each lab here takes one piece of the CS0-004 Domain 1 objectives, creates the activity in my lab, and then investigates it the way an analyst would.

Domain 1 is 34% of the exam and where most of the performance-based questions (PBQs) come from: reading logs, packets, commands and email headers, then naming what you see. Objectives 1.2 and 1.3 are "given a scenario" objectives, so those labs go deeper. 1.1, 1.4, 1.5 and 1.6 are mostly "explain" or "summarize", so those labs are shorter and focus on making the concepts concrete.

## How each lab is written up

Every lab page follows the same layout:

1. **Objective:** the exam bullet(s) it covers.
2. **What I did:** the setup or attack, with the commands and which machine they ran on.
3. **What I found:** the logs, alerts and packets that showed it, with screenshots.
4. **Mapping:** the CySA+ objective and the MITRE ATT&CK technique, where one fits.
5. **Lessons learned:** what I'd look for next time, and what I'd tune or fix.

## Ground rules

- Every lab starts from the `clean-baseline` snapshots taken at the end of Part 1, and I roll back when I'm done.
- Attacks only come from KALI-01 on the attacker network (ATK), so they cross the firewall and the sensor like a real outside attacker would.
- Everything stays inside the lab. Nothing targets real systems.

## Lab index

The labs are numbered in the order I do them. **Needs** lists anything beyond the Part 1 core lab.

### Lab 0: Before the Domain 1 labs

| Lab | Topic | Needs | Status |
| --- | --- | --- | --- |
| 0 | Tighten the ATK firewall rule: Kali can currently reach everything, including SSH on the SIEM | | ☐ |

<details>
<summary><b>1.1 System and network architecture concepts</b> (8 labs)</summary>

| Lab | Topic | Needs | Status |
| --- | --- | --- | --- |
| 1.1-A | Build a trustworthy logging pipeline: ingestion, integrity, time sync, retention | | ☐ |
| 1.1-B | OS hardening, critical files and system processes | | ☐ |
| 1.1-C | Virtualization, containers, cloud native and APIs | Docker on UBU-SRV-01 | ☐ |
| 1.1-D | IAM, PAM, authentication/authorization and secrets | DC-01 | ☐ |
| 1.1-E | Encryption and data protection | | ☐ |
| 1.1-F | Network architecture: segmentation, ZTNA, SASE, hybrid cloud | | ☐ |
| 1.1-G | Device management (endpoint and mobile) | | ☐ |
| 1.1-H | Critical infrastructure: OT, ICS, SCADA | OT simulator | ☐ |

</details>

<details>
<summary><b>1.2 Analyze indicators of potential malicious activity</b> (7 labs, PBQ-heavy)</summary>

| Lab | Topic | Needs | Status |
| --- | --- | --- | --- |
| 1.2-A | Network indicators: rogue devices, enumeration, unexpected ports, anomalous traffic | | ☐ |
| 1.2-B | Host indicators: resource use, rogue processes, LOLBins, file changes, exfiltration | | ☐ |
| 1.2-C | Application indicators: service disruption and anomalous activity | Apache on UBU-SRV-01 | ☐ |
| 1.2-D | Cloud indicators: anomalous activity and resource compromise | Free cloud account | ☐ |
| 1.2-E | Social engineering: typosquatting and URL shorteners | | ☐ |
| 1.2-F | Identity indicators: account compromise, unauthorized access, impossible travel | DC-01 | ☐ |
| 1.2-G | Email attacks: phishing and business email compromise (BEC) | | ☐ |

</details>

<details>
<summary><b>1.3 Use tools to determine malicious activity</b> (10 labs, PBQ-heavy)</summary>

| Lab | Topic | Needs | Status |
| --- | --- | --- | --- |
| 1.3-A | Decoding and parsing with CyberChef | | ☐ |
| 1.3-B | Packet analysis with Wireshark and tcpdump | | ☐ |
| 1.3-C | IDS/IPS rules with Snort and Suricata | | ☐ |
| 1.3-D | Zeek | | ☐ |
| 1.3-E | SIEM log analysis in Wazuh | | ☐ |
| 1.3-F | Threat intel platforms and domain/IP reputation | | ☐ |
| 1.3-G | Endpoint security: EDR/XDR and MDM | | ☐ |
| 1.3-H | File analysis and sandboxing: strings, VirusTotal, YARA | | ☐ |
| 1.3-I | Pattern recognition, suspicious commands, email analysis, UEBA | | ☐ |
| 1.3-J | File formats and scripting: JSON, XML, YAML, EVTX, Python, PowerShell, shell | | ☐ |

</details>

<details>
<summary><b>1.4 Threat intelligence and threat hunting</b> (6 labs)</summary>

| Lab | Topic | Needs | Status |
| --- | --- | --- | --- |
| 1.4-A | MITRE ATT&CK heat map and detection coverage | | ☐ |
| 1.4-B | Pyramid of Pain and IoC types (atomic vs behavioral) | | ☐ |
| 1.4-C | Intel lifecycle, collection sources, confidence and attribution | | ☐ |
| 1.4-D | Hypothesis-driven threat hunt, including an insider threat | | ☐ |
| 1.4-E | Threat modeling with STRIDE, and threat mapping | | ☐ |
| 1.4-F | Cyber deception: honeypots and honeytokens | | ☐ |

</details>

<details>
<summary><b>1.5 Efficiency and process improvement</b> (5 labs)</summary>

| Lab | Topic | Needs | Status |
| --- | --- | --- | --- |
| 1.5-A | Playbooks, runbooks and team coordination | | ☐ |
| 1.5-B | SOAR automation with webhooks, APIs and enrichment | | ☐ |
| 1.5-C | Infrastructure as code (IaC) | | ☐ |
| 1.5-D | Rule/alert tuning and dashboards | | ☐ |
| 1.5-E | Tool integration: APIs, webhooks, plug-ins | | ☐ |

</details>

<details>
<summary><b>1.6 AI in security operations</b> (3 labs)</summary>

| Lab | Topic | Needs | Status |
| --- | --- | --- | --- |
| 1.6-A | Local AI for SOC use cases (no data leaves the lab) | Local LLM | ☐ |
| 1.6-B | AI risks: hallucinations, data exposure, malicious prompts, model poisoning | | ☐ |
| 1.6-C | AI governance: usage policy and compliance | | ☐ |

</details>

## Objective coverage

| Objective | Exam verb | Labs |
| --- | --- | --- |
| 1.1 System and network architecture concepts | Explain | 1.1-A to 1.1-H |
| 1.2 Indicators of potential malicious activity | **Given a scenario** | 1.2-A to 1.2-G |
| 1.3 Tools to determine malicious activity | **Given a scenario** | 1.3-A to 1.3-J |
| 1.4 Threat intelligence and threat hunting | Explain | 1.4-A to 1.4-F |
| 1.5 Efficiency and process improvement | Explain | 1.5-A to 1.5-E |
| 1.6 AI in security operations | Summarize | 1.6-A to 1.6-C |

---
← [Part 1: Lab build log](../../lab-build/README.md) · [Home](../../README.md)
