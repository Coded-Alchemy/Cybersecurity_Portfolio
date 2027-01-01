# SOC Investigation Report: Suspected Unauthorized Authentication

> **Case ID:** EHS-SIA-SIM-001  
> **Investigation window:** October 1, 2026, 14:00–14:15 UTC  
> **Disposition:** Escalate  
> **Assessment:** Suspected unauthorized authentication  
> **Application:** `ehs_billing`  
> **Target asset:** `EHS-WS-01`

## 1. Executive Summary

During a review of authentication activity associated with the `jblake` account, five consecutive failed login attempts were identified from source IP address `192.0.2.44`. The attempts occurred at one-second intervals and were followed by a successful authentication from the same source.

The source address was outside the expected internal client network, `10.20.1.0/24`. A separate successful authentication from the expected internal network was also observed approximately 30 seconds after the first external failure, while the external failures continued.

The repeated failures, regular timing, unexpected source network, and subsequent success are suspicious and may indicate automated credential-guessing activity. The evidence supports escalation for validation. It does **not**, by itself, confirm account compromise, data theft, or unauthorized changes to the application.

## 2. Scope and Investigation Details

| Field | Value |
|---|---|
| Scenario ID | `EHS-SIA-SIM-001` |
| Account under investigation | `jblake` |
| Application | `ehs_billing` |
| Target asset | `EHS-WS-01` |
| Suspicious source IP | `192.0.2.44` |
| Expected internal client network | `10.20.1.0/24` |
| Date | October 1, 2026 |
| Time window | 14:00–14:15 UTC |

All searches were limited to the assigned scenario and the absolute UTC investigation window.

## 3. Findings and Supporting Evidence

### 3.1 Repeated authentication failures from an unexpected source

Five failed authentication events associated with `jblake` originated from `192.0.2.44`.

**Supporting event IDs:**

- `evt-000001`
- `evt-000002`
- `evt-000003`
- `evt-000004`
- `evt-000005`

The failures occurred exactly one second apart. This regular interval may indicate automated activity. Because the source was outside the expected internal client network, the activity requires further validation.

### 3.2 Successful authentication from the same source

A successful authentication from `192.0.2.44` was recorded after the five failures.

**Successful authentication event:** `evt-000006`

A success following repeated failures increases the concern associated with the activity. However, the event alone does not establish whether the authentication was performed by the legitimate account holder or an unauthorized party.

### 3.3 Comparison with Maya Thompson's authentication activity

Maya Thompson's activity was reviewed as a comparison. Her authentication attempts originated from the expected internal client network, `10.20.1.0/24`. Two failed attempts preceded her successful login, and the timing appeared consistent with human interaction.

| Indicator | Jordan Blake (`jblake`) | Maya Thompson (`mthompson`) |
|---|---|---|
| Source network | Outside expected internal network | Expected internal network |
| Failed attempts before success | 5 | 2 |
| Timing observation | Exactly one second apart | Appeared consistent with human response time |
| Assessment | Suspicious; investigate further | Appeared consistent with expected activity |

**Maya supporting event IDs:** `evt-000011`, `evt-000012`

The comparison is contextual evidence, not proof that Maya's activity was benign or that Jordan's account was compromised.

## 4. Analysis

The following observations support escalation:

1. Five consecutive failed login attempts were associated with the `jblake` account.
2. The failures occurred at exact one-second intervals, which may indicate automation.
3. The source IP, `192.0.2.44`, was outside the expected internal client network.
4. A successful authentication from that same source followed the failures.
5. A separate successful authentication from the expected internal network occurred approximately 30 seconds after the first external failure, and the external failures continued.

This pattern is consistent with possible automated credential-guessing or other suspicious authentication activity. The available evidence does not identify the actor, establish intent, or demonstrate what actions were performed after the successful login.

## 5. Unresolved Questions

The following questions remain open and should be addressed by the next analyst:

- Was RDP or another remote-access method used to establish a foothold on `EHS-WS-01`?
- Why was `EHS-WS-01` receiving login attempts from different source IP addresses during the same period?
- What actions were performed in the `ehs_billing` application after the successful authentication from `192.0.2.44`?
- What privileges and access does the `jblake` account have within `ehs_billing`?
- Can the successful external authentication be validated as legitimate user activity?

## 6. Recommended Follow-up Actions

| Priority | Action | Investigation objective |
|---|---|---|
| High | Review the records for `evt-000006` and related authentication telemetry | Validate the successful external authentication |
| High | Review `ehs_billing` application audit logs | Determine what actions followed the successful login |
| High | Review the privileges assigned to `jblake` | Establish the account's potential access and impact |
| High | Review RDP and other remote-access logs for `EHS-WS-01` | Determine whether remote access or a foothold is indicated |
| Medium | Correlate endpoint telemetry from `EHS-WS-01` | Identify related suspicious endpoint activity |
| Medium | Review other authentication events from the relevant sources | Identify additional related activity |

Preserve the relevant authentication records and event IDs so that the next analyst can reproduce and extend the investigation.

## 7. Disposition and Conclusion

**Disposition: Escalate**

**Supported conclusion: Suspected unauthorized authentication**

The authentication activity associated with `jblake` warrants escalation to Tier 2 SOC or the incident response team. Five consecutive failures from an unexpected external source, exact one-second intervals, and a subsequent successful authentication form a suspicious pattern that requires validation.

The current evidence does not confirm account compromise, data theft, or unauthorized modification of application data. Further authentication, endpoint, remote-access, and application audit-log analysis is needed to determine whether unauthorized access occurred and whether the account or asset was affected.

## 8. Analyst Handoff

| Handoff field | Detail |
|---|---|
| Scenario | `EHS-SIA-SIM-001` |
| Account | `jblake` |
| Suspicious source | `192.0.2.44` |
| Application | `ehs_billing` |
| Asset | `EHS-WS-01` |
| Investigation window | October 1, 2026, 14:00–14:15 UTC |
| Primary event IDs | `evt-000001` through `evt-000006` |
| Disposition | Escalate |
| Evidence limitation | The authentication pattern supports suspected unauthorized authentication but does not independently confirm compromise or data theft. |

### Reproduction query recorded in the simulation

```text
scenario_id="EHS-SIA-SIM-001" user_id="jblake"
| sort(field=@timestamp, order=asc, limit=2000)
| select([event_id, @timestamp, user_id, src_ip, application, asset_id, action, outcome])
```

### Evidence note

The source simulation results recorded the findings and event IDs above. Pinned evidence IDs were not recorded in the exported results. This report therefore references the event IDs listed in the simulation and does not claim that separate evidence artifacts were pinned or independently preserved.

---

*Prepared as a training-simulation SOC investigation report. The findings and conclusions are limited to the supplied simulation results and should not be represented as a real-world incident.*
