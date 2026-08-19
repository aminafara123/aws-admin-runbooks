# aws-admin-runbooks

A working set of AWS operations runbooks, the documented, repeatable procedures a cloud administrator actually runs: identity lifecycle, patching, backup and restore drills, alarm response, and monthly maintenance.

## Why I built this

Six years of systems administration taught me that the difference between a calm operations team and a chaotic one is rarely the tooling, it's whether the routine work is written down, repeatable, and tested. When I moved my focus to AWS, I wrote my runbooks the way I'd want to inherit them: exact steps, console paths *and* CLI equivalents, verification at the end, and a rollback path when things go sideways.

## What this demonstrates

- Cloud administration as a discipline: IAM lifecycle, patch management with SSM, backup/restore with actual restore testing, alarm response, and scheduled maintenance
- Operational writing: every runbook has preconditions, numbered steps, verification, and rollback, the format on-call teams depend on
- Judgment about safety: least-privilege defaults, "check before you change" steps, and explicit warnings where actions are destructive
- AWS console *and* CLI fluency, procedures are written so either path works

## The runbooks

| # | Runbook | Cadence |
|---|---------|---------|
| 01 | [IAM user lifecycle, onboarding & offboarding](runbooks/01-iam-user-lifecycle.md) | On demand |
| 02 | [Patching EC2 with Systems Manager](runbooks/02-patching-with-ssm.md) | Monthly |
| 03 | [Backup & restore drill (EBS + RDS)](runbooks/03-backup-restore-drill.md) | Quarterly drill |
| 04 | [Responding to a CloudWatch alarm](runbooks/04-alarm-response.md) | On alarm |
| 05 | [Monthly account maintenance checklist](runbooks/05-monthly-maintenance.md) | Monthly |

Each runbook is written against a real personal AWS account hardened with my [aws-security-baseline](https://github.com/aminafara123/aws-security-baseline) project, and assumes that baseline (CloudTrail, GuardDuty, budget alarms) is in place.

## How to use this repository

1. Read a runbook top to bottom before executing it, never mid-incident for the first time.
2. Execute in a personal/sandbox AWS account first. Every runbook lists its blast radius under "Preconditions".
3. Adapt the placeholders (account IDs, region, tag values) to your environment, conventions used here match my other repositories (`us-east-1` default, resources tagged `Owner`/`Project`).

## What I'd add next

- Runbooks as code: convert the repeatable ones (patching, snapshots) to SSM Automation documents once the manual versions are proven
- An incident postmortem template and a change-log convention
- Entra ID / Microsoft 365 companion runbooks for hybrid environments

## About me

I'm Al Amin Bashir Afara, I spent seven years in IT (systems administration, infrastructure, and support) before completing a BSc in Computer Science, and I'm now focused on cloud operations and administration on AWS. I'm open to remote cloud administration, GRC, and FinOps roles.

GitHub: https://github.com/aminafara123 · LinkedIn: https://www.linkedin.com/in/aminafara · Email: aminafara123@gmail.com

## License

MIT, see [LICENSE](LICENSE).
