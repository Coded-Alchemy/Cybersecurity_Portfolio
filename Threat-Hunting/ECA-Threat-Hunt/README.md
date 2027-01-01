# Threat Hunt: Suspicious Web Traffic in AWS CloudWatch Logs

A Splunk threat hunt looking for indicators of data exfiltration in AWS CloudWatch web traffic logs.

**Report:** [Threat_Hunting_Homework.md](Threat_Hunting_Homework.md)

## Hypothesis

The AWS CloudWatch logs contain IOCs that would indicate data exfiltration.

## Scope

| Item | Detail |
|---|---|
| Dataset | Cybersecurity: Suspicious Web Threat Interactions |
| Data file | `CloudWatch_Traffic_Web_Attack.csv` |
| Tools | Splunk ES and SPL |
| Activity window | 4/25/2024 – 4/26/2024 |
| ATT&CK focus | T1530 (Data from Cloud Storage), T1048 (Exfiltration Over Alternative Protocol) |

## Key Findings

Suspected data exfiltration over port 443, involving two source IPs:

| IP | Observation |
|---|---|
| `155.91.45.242` | 28 connections, with transfers growing from about 4.5 MB to as much as 24 MB |
| `165.225.240.79` | 18 connections, 11 of them receiving close to 2 MB each |

The report recommends escalation to Incident Response.

## Report Structure

1. **Prepare:** hypothesis, objective, data source and fields
2. **Execute:** methodology, SPL queries and findings
3. **Act:** analysis and investigation
4. **Know:** IOCs, next steps, containment and knowledge sharing
