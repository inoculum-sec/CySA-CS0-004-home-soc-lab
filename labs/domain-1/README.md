# Part 2: Domain 1 labs (Security Operations)

Part 1 was all about building the lab. Now it's time to actually use it.

For each lab I pick a piece of the Domain 1 objectives, make it happen in my lab, and then go find the evidence like I would on the job. Reading about a port scan is one thing. Running one and then tracking it down in the firewall logs, the IDS and the SIEM is how it really sticks.

I'm starting with Domain 1 because it's the biggest chunk of the exam (34%), and it's where most of the hands-on PBQs come from: look at some logs, packets, commands or email headers, and figure out what's going on. Objectives 1.2 and 1.3 are the "given a scenario" ones, so I'm spending the most time there. The rest are more "explain it" topics, so those labs are shorter and mostly about seeing the concept for myself.

## How I write up each lab

I keep every write-up in the same shape so they're easy to follow:

1. **Objective:** what part of the exam this covers.
2. **What I did:** the setup or attack, the commands I ran, and which machine I ran them on.
3. **What I found:** the logs, alerts and packets that gave it away, with screenshots.
4. **Mapping:** the CySA+ objective, plus the MITRE ATT&CK technique when there is one.
5. **Lessons learned:** what I'd look for next time, and anything I'd tune or fix.

## Ground rules

- I start every lab from the `clean-baseline` snapshots I took at the end of Part 1, and roll back when I'm done. That way one lab's mess never leaks into the next.
- Attacks only come from Kali on the attacker network. That forces them through the firewall and past the sensor, the same way a real outside attacker would come in.
- Everything stays inside my lab. Nothing here touches real systems.

## Lab index

Here's the full list, in the order I'm working through them. The **Needs** column flags anything I still have to add to the lab first.

### Lab 0: Before the Domain 1 labs

| Lab | Topic | Needs | Status |
| --- | --- | --- | --- |
| 0 | Tighten the ATK firewall rule. Right now Kali can reach everything, even SSH on my SIEM, so that gets fixed first | | ☐ |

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

A quick view of which labs cover which objective:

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
