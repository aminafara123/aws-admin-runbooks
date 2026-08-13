# Runbook 03: Backup & restore drill (EBS + RDS)

**Cadence:** backups continuous/daily; **restore drill quarterly** · **Risk:** low (drill restores to new resources) · **Time:** 45–90 min

> The sysadmin rule that transfers straight to cloud: **a backup you haven't restored is a hope, not a backup.** This runbook covers both the backup configuration check and the quarterly proof-by-restore.

## Preconditions

- AWS Backup (or equivalent snapshot automation) is configured; RDS automated backups enabled (7+ day retention).
- The drill restores to **new** resources, it never touches the originals. Blast radius: a few cents of temporary resources, cleaned up in the final step.

## A. Backup health check (monthly, 10 min)

1. AWS Backup → Jobs: any failed/expired jobs this month? Every failure gets a ticket.
2. Spot-check coverage: pick two EC2 volumes and the RDS instance; confirm each has a recovery point newer than 24h:
   ```bash
   aws rds describe-db-instances --db-instance-identifier mydb \
     --query 'DBInstances[0].LatestRestorableTime'
   ```
3. Confirm retention matches policy (e.g. 35 days) and that nothing critical is untagged/out of plan, untagged resources are how "we thought it was backed up" happens.

## B. Quarterly restore drill

### EBS

1. Pick a recent snapshot of a real volume. Create a new volume from it (same AZ as a test instance):
   ```bash
   aws ec2 create-volume --snapshot-id snap-........ --availability-zone us-east-1a
   ```
2. Attach to a test instance, mount read-only, and verify actual files:
   ```bash
   sudo mkdir /mnt/drill && sudo mount -o ro /dev/xvdf1 /mnt/drill
   ls -la /mnt/drill/var/www   # or wherever the real data lives
   ```
3. Record: snapshot ID, restore time (minutes from create-volume to verified files), verification performed.

### RDS

1. Restore to a **new** instance (point-in-time or latest):
   ```bash
   aws rds restore-db-instance-to-point-in-time \
     --source-db-instance-identifier mydb \
     --target-db-instance-identifier mydb-drill-$(date +%Y%m%d) \
     --use-latest-restorable-time --db-instance-class db.t4g.micro
   ```
2. When available, connect from an app-tier host and run a verification query against real data (row counts on a known table, most-recent record timestamp).
3. Record restore time end-to-end, this number *is* your realistic RTO, and it belongs in the risk register, not in someone's head.

### Cleanup (do not skip)

```bash
aws rds delete-db-instance --db-instance-identifier mydb-drill-YYYYMMDD \
  --skip-final-snapshot
# unmount, detach, and delete the drill EBS volume
```

Verify the drill resources are gone the same day, leftover drill instances are a classic silent cost.

## Rollback

None needed, the drill never modifies originals. If a restore FAILS, that is the drill working: open a high-priority ticket, because it means real recovery would also have failed.

## Evidence to retain

Drill date, recovery points used, measured restore times, verification output, cleanup confirmation. This is exactly the evidence an ISO 27001/SOC 2 auditor asks for under backup controls (see aws-grc-toolkit → evidence checklist).
