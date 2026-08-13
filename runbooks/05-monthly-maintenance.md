# Runbook 05: Monthly account maintenance checklist

**Cadence:** monthly, first working week · **Risk:** low (read-mostly; changes go through their own runbooks) · **Time:** ~1 hour

The boring hour that prevents the exciting ones. Work down the list; anything failing spawns a ticket rather than an on-the-spot fix (fixes follow their own runbooks with their own rollbacks).

## Identity & access

- [ ] Run the IAM credential report (IAM → Credential report). Flag: console users without MFA, access keys > 90 days old, credentials unused > 90 days, any root access keys (should be none, ever).
- [ ] Review IAM Access Analyzer findings, anything shared outside the account that shouldn't be?
- [ ] Confirm leavers this month were fully offboarded (Runbook 01 tickets closed).
- *(Faster path: run my [aws-security-auditor](https://github.com/aminafara123/aws-security-auditor), its IAM checks cover the first bullet in one command.)*

## Security posture

- [ ] GuardDuty: review the month's findings; confirm none sat unacknowledged.
- [ ] Security Hub: CIS score trend, up, flat, or down vs last month? Down needs a reason.
- [ ] AWS Config: any resources newly non-compliant? Each one is a ticket.
- [ ] CloudTrail: still logging (trail active, no delivery errors)?

## Operations

- [ ] Patch compliance (Runbook 02): any non-compliant managed nodes? Any *unmanaged* instances that should be managed?
- [ ] Backup jobs (Runbook 03A): failures this month? Quarterly drill due?
- [ ] CloudWatch alarms: any in `INSUFFICIENT_DATA` (broken check?) or flapping (needs tuning)? Any alarm that fired 3+ times without a root-cause ticket?
- [ ] Snapshots/AMIs: delete drill leftovers and anything past retention.

## Cost (10 minutes: full version in aws-finops-starter)

- [ ] Bill vs last month: explain every service line that moved more than 20%.
- [ ] Untagged resources: everything carries `Owner` and `Project` tags; tag or terminate.
- [ ] Obvious waste: unattached EBS volumes, unassociated Elastic IPs, idle load balancers, stopped-but-not-needed instances.
- [ ] Budget alert thresholds still sane for current usage?

## Housekeeping

- [ ] Review this month's tickets for patterns, three tickets with the same shape mean a missing automation or a missing runbook.
- [ ] Update any runbook that lied to you this month (a step that didn't match reality). Runbooks rot unless maintained; maintenance day is when they get fixed.

## Output

A short monthly note (five bullets max): posture trend, cost trend, incidents, exceptions carried, actions raised. Filed where the team (or future you) can find it, this note is also exactly what a GRC review or audit wants to see exists.
