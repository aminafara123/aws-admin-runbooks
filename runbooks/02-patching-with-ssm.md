# Runbook 02: Patching EC2 with Systems Manager

**Cadence:** monthly (or on critical CVE) · **Risk:** medium (reboots) · **Time:** 30–60 min plus scan time

## Preconditions

- Instances have the SSM agent (Amazon Linux/Ubuntu AMIs: preinstalled) and an instance profile including `AmazonSSMManagedInstanceCore`.
- Instances appear as **Managed nodes** in Systems Manager → Fleet Manager. If a node is missing, fix that first (role, agent, or VPC endpoint/NAT reachability), an unmanaged node is an unpatched node.
- A maintenance window is agreed (for anything user-facing) and stakeholders are notified.
- Blast radius: the instances targeted in step 3, start with non-production.

## Procedure

1. **Snapshot before you patch.** For each in-scope instance, snapshot the root volume (or confirm last night's backup completed, see Runbook 03):
   ```bash
   aws ec2 create-snapshot --volume-id vol-........ \
     --description "pre-patch $(date +%F) i-........"
   ```
2. **Scan first, patch second.** Run `AWS-RunPatchBaseline` with **Operation = Scan** against the target group (tag-based targeting: `Patch Group` tag). Review Systems Manager → Patch Manager → Compliance: what's missing, and is anything flagged critical?
3. **Patch non-production first.** Run `AWS-RunPatchBaseline` with **Operation = Install** targeting the non-prod `Patch Group`. Console: Patch Manager → Patch now, or:
   ```bash
   aws ssm send-command --document-name "AWS-RunPatchBaseline" \
     --targets "Key=tag:Patch Group,Values=nonprod" \
     --parameters 'Operation=Install' \
     --max-concurrency "50%" --max-errors "1"
   ```
   `--max-errors 1` halts the rollout on the first failure instead of marching on.
4. **Verify non-prod:** instances rebooted cleanly (status checks 2/2), the application answers, Patch Manager compliance shows **Compliant**.
5. **Patch production** the same way, inside the maintenance window, `--max-concurrency` low enough that the service stays up (one AZ at a time for anything load-balanced).
6. **Confirm compliance account-wide:** Patch Manager → Compliance should show zero non-compliant in-scope nodes. Anything still red gets a ticket, not a shrug.

## Rollback

A patch broke something: stop the instance, detach the root volume, restore from the pre-patch snapshot (create volume from snapshot → attach → start), or restore the whole instance from AMI/backup. This is why step 1 is not optional.

## Notes

- Patch *baselines* define what "compliant" means (which severities, approval delay days). Review the baseline quarterly, an unreviewed baseline silently drifts from policy.
- Windows nodes: same document, but schedule around forced reboots and confirm the maintenance window covers the longer install times.

## Evidence to retain

Scan-before and compliance-after screenshots (or `describe-instance-patch-states` output), the send-command IDs, and the change/maintenance ticket. Maps to vulnerability-management evidence in my aws-grc-toolkit repo.
