# Runbook 04: Responding to a CloudWatch alarm

**Cadence:** on alarm · **Risk:** varies with the action taken · **Time:** first assessment inside 15 min

## Preconditions

- Alarms route somewhere a human sees (SNS → email/chat, my aws-security-baseline wires this for GuardDuty and billing; workload alarms follow the same pattern).
- You know where the runbooks live (this repo) and can access the AWS console/CLI with MFA.

## The response pattern

Triage discipline from six years of tickets, applied to cloud alarms: **acknowledge → assess → stabilize → root-cause → close with notes.** Never jump straight to "fix" on a system you haven't assessed.

### 1. Acknowledge (minute 0–2)

Note the alarm name, time, and metric. Tell whoever shares the on-call channel that you have it. Duplicate/flapping alarm? Still acknowledge, flapping is itself a finding (threshold or check needs tuning).

### 2. Assess (minute 2–15)

- Open the alarm → the metric graph. Is it a spike, a step-change, or a slow ramp? Since when exactly?
- **Correlate with change:** what happened at that timestamp? CloudTrail → Event history filtered around the alarm time answers "what changed" faster than any hunch. Deploys, config changes, scaling events, patching (Runbook 02 just ran?).
- Widen one level: is it one instance or the fleet? One AZ or all? The answer usually halves the hypothesis space.
- Decide severity honestly: user-facing impact now (act now), degradation heading toward impact (act this hour), or informational (ticket for business hours).

### 3. Stabilize first, root-cause second

Common first moves by alarm type, smallest reversible action first:

| Alarm | First move | Notes |
|---|---|---|
| CPU/memory high on one instance | Identify the process (SSM Session Manager → `top`); restart the service if it's a known leak | Session Manager, not SSH, no open ports, session is logged |
| Status check failed | Reboot the instance; if repeated, stop/start (new host) | Check the underlying volume/host events first |
| ALB 5xx spike | Check target health, then recent deploy; roll back the deploy before debugging it live | Rollback is stabilization, not defeat |
| RDS storage/connections | Free storage: extend (reversible); connections: find the leaking client in `pg_stat_activity` | Never "fix" by raising `max_connections` blind |
| Billing/budget alarm | Cost Explorer → group by service, find the new spend line | See aws-finops-starter → cost review runbook |
| GuardDuty finding | Do **not** treat as an ops ticket, follow the security path (my aws-auto-remediation README's escalation notes) | Evidence preservation before "fixing" |

### 4. Root-cause and close

- Once stable, find *why* (the CloudTrail correlation from step 2 usually has it).
- Close the alarm ticket with: timeline, what stabilized it, root cause, and the follow-up action (tune the threshold, fix the leak, automate the response). An alarm closed without notes will be re-triaged from scratch next month, by you.

## Rollback

Every stabilization above is chosen to be reversible (restart, reboot, extend, roll back a deploy). If you're about to take an irreversible action mid-incident, stop and get a second person.

## Evidence to retain

Ticket with timeline and root cause; screenshot of the metric around the event. Recurring alarms feed the monthly maintenance review (Runbook 05).
