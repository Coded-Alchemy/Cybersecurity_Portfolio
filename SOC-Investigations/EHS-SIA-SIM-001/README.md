# EHS-SIA-SIM-001 — SOC Investigation

**Investigation:** Suspected Unauthorized Authentication  
**Environment:** Ellington Cyber Academy — Simulation 1  
**Disposition:** Escalate  
**Assessment:** Suspected unauthorized authentication  
**Investigation window:** October 1, 2026, 14:00–14:15 UTC

## Overview

This case study documents a simulated SOC investigation into suspicious authentication activity associated with the `jblake` account and the `ehs_billing` application.

The investigation identified five consecutive failed authentication attempts from `192.0.2.44`, followed by a successful authentication from the same source. The failures occurred at exact one-second intervals. The source was outside the expected internal client network, `10.20.1.0/24`.

The observed pattern raised concern for possible automated credential-guessing activity. The case was escalated because the available evidence supported suspected unauthorized authentication, but did not prove account compromise or data theft.

## Key Findings

| Indicator | Finding |
|---|---|
| Account | `jblake` |
| Suspicious source IP | `192.0.2.44` |
| Failed authentication attempts | 5 |
| Timing between failures | Exactly 1 second |
| Successful authentication event | `evt-000006` |
| Application | `ehs_billing` |
| Target asset | `EHS-WS-01` |
| Expected internal network | `10.20.1.0/24` |
| Disposition | Escalate |

### Supporting event IDs

**Jordan Blake (`jblake`):**
- Failed attempts: `evt-000001` through `evt-000005`
- Successful authentication: `evt-000006`

**Maya Thompson (`mthompson`) comparison:**
- `evt-000011`
- `evt-000012`

Maya's activity originated from the expected internal network and included two failed attempts before success. Its timing appeared more consistent with normal human interaction. This comparison provides context; it does not independently prove that the activity was benign.

## Investigation Approach

The simulation investigation used a defined scenario scope and an absolute UTC time window. Searches were performed against the assigned scenario rather than relying on ingestion time.

The following query was used to review Jordan's authentication records and select relevant fields:

```text
scenario_id="EHS-SIA-SIM-001" user_id="jblake"
| sort(field=@timestamp, order=asc, limit=2000)
| select([event_id, @timestamp, user_id, src_ip, application, asset_id, action, outcome])
```

A grouped summary was also used to count records by account, source IP, and outcome:

```text
scenario_id="EHS-SIA-SIM-001" source_type="authentication" user_id="jblake"
| groupBy([user_id, src_ip, outcome], function=count())
```

## Analyst Assessment

The combination of repeated authentication failures, exact one-second intervals, an unexpected external source, and a subsequent successful authentication warranted escalation.

**Conclusion:** Suspected unauthorized authentication.

The available simulation evidence did not establish:
- That the account was definitively compromised.
- That data was accessed or exfiltrated.
- What actions were performed in the billing application after the successful login.
- Whether RDP or another remote-access method was used on `EHS-WS-01`.
- The level of privilege held by `jblake` in `ehs_billing`.

These questions were documented for the next analyst rather than answered through unsupported assumptions.

## Recommended Follow-up

1. Validate the successful authentication represented by `evt-000006`.
2. Review `ehs_billing` audit logs to identify actions after the successful login.
3. Determine the privileges assigned to `jblake`.
4. Review RDP and other remote-access logs for `EHS-WS-01`.
5. Correlate endpoint telemetry and related authentication activity.

## Report

See **[SOC Investigation Report](SOC_Investigation_Report.md)** for the full investigation narrative, evidence references, analysis, unresolved questions, recommended actions, and analyst handoff.

## Skills Demonstrated

- Authentication log analysis
- Time-bounded investigation and scope control
- Identification of suspicious authentication patterns
- Source IP and network-context analysis
- Event ID documentation
- Evidence-based incident assessment
- Escalation and Tier 2 handoff writing
- Clear documentation of investigative limitations

## Environment and Evidence Notes

This is a training simulation completed through Ellington Cyber Academy. Findings in this repository are limited to the simulation results supplied for case `EHS-SIA-SIM-001`.

The exported simulation results listed the supporting event IDs, but recorded no pinned evidence IDs. No additional logs or evidence artifacts are claimed in this case study.

---

*Training portfolio artifact. This case study is not a report of a confirmed real-world security incident.*
