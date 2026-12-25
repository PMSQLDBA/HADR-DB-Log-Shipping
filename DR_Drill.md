<!--
SQL Server Log Shipping DR Drill SOP
Environment: Alpha / Beta | Database: Advworks
Format: GitHub Flavored Markdown
-->

# SQL Server Log Shipping – Disaster Recovery Drill SOP

**Activity:** Planned failover and failback between Primary and Secondary SQL Servers  
**Environment:** Alpha / Advworks ⇄ Beta / Advworks  
**Document version:** 1.0

## Contents

- [Purpose](#1-purpose)
- [Scope and Environment](#2-scope-and-environment)
- [Roles and Responsibilities](#3-roles-and-responsibilities)
- [Preconditions and Safety Controls](#4-preconditions-and-safety-controls)
- [Pre-DR Health Checks](#5-pre-dr-health-checks)
- [Planned Failover: Alpha to Beta](#6-activity-1--planned-failover-from-alpha-to-beta)
- [Reverse Log Shipping: Beta to Alpha](#7-activity-2--establish-reverse-log-shipping-from-beta-to-alpha)
- [Planned Failback: Beta to Alpha](#8-activity-3--planned-failback-from-beta-to-alpha)
- [Post-DR Validation](#9-post-dr-validation)
- [Final Configuration](#10-final-expected-configuration)
- [Operational Considerations](#11-operational-considerations-and-common-failure-points)
- [DR Execution Record](#12-dr-execution-record)
- [DR Metrics and Results](#13-dr-metrics-and-results)
- [Go / No-Go and Sign-off](#14-go--no-go-and-sign-off)
- [Microsoft Documentation](#15-microsoft-documentation)

## DR topology at a glance

```mermaid
flowchart TD
    A["Phase 1: Alpha<br/>Advworks - PRIMARY"] -->|Log backups / copy / restore| B["Beta<br/>Advworks - SECONDARY"]
    B -->|After failover: reverse Log Shipping| C["Alpha<br/>Advworks - SECONDARY"]
    C -->|After failback: original Log Shipping| D["Alpha<br/>Advworks - PRIMARY"]
    D -->|Log backups / copy / restore| E["Beta<br/>Advworks - SECONDARY"]
```

> [!CAUTION]
> Only one server may accept production writes at a time. Do not recover both database copies for simultaneous production use. Validate the log chain before configuring reverse Log Shipping or switching roles back.

**TECHNICAL STANDARD OPERATING PROCEDURE**

# SQL Server Log Shipping – Disaster Recovery Drill

**Planned Failover and Failback – Alpha ⇄ Beta**

| Document Attribute | Value |
| --- | --- |
| Primary SQL Server (initial) | Alpha |
| Primary Database (initial) | Advworks |
| Secondary SQL Server (initial) | Beta |
| Secondary Database (initial) | Advworks |
| DR method | SQL Server Transaction Log Shipping – manual role transition |
| Document type | Technical SOP / Change Execution Runbook |
| Version | 1.0 |
| Status | Execution template – validate environment-specific values before use |

> [!WARNING]
> **IMPORTANT – REVIEW BEFORE EXECUTION:** This SOP is a controlled runbook template. Replace example paths and job names with the actual configured values. Test the exact sequence in a non-production environment first. A role switch is not simply a matter of enabling the old jobs: the old primary must be brought onto the new primary’s log chain before reverse log shipping can operate.

## Document Control

| Role | Name | Date / Approval |
| --- | --- | --- |
| Prepared by | [DBA Name] | [Date] |
| Reviewed by | [DBA Lead / Manager] | [Date] |
| Application owner approval | [Name] | [Date] |
| Change manager approval | [Name / CAB] | [Change ID] |

## 1. Purpose

This SOP describes a planned SQL Server Log Shipping disaster recovery drill for database Advworks. It covers the initial production topology, controlled failover from Alpha to Beta, reverse Log Shipping from Beta to Alpha, and planned failback to Alpha.

The objective is to validate operational readiness, transaction-log synchronization, database recovery, application connectivity, and the ability to restore the original topology.

## 2. Scope and Environment

| Role / Item | Initial configuration |
| --- | --- |
| Primary server | Alpha |
| Primary database | Advworks |
| Secondary server | Beta |
| Secondary database | Advworks |
| Initial log flow | Alpha → Beta |
| After failover | Beta Primary → Alpha Secondary |
| After failback | Alpha Primary → Beta Secondary |

This SOP assumes that SQL Server Log Shipping is already configured and healthy from Alpha to Beta. The actual SQL Server versions, instance names, backup shares, copy destinations, restore directories, job names, schedules, monitor configuration, and service accounts must be recorded in the change ticket before execution.

## 3. Roles and Responsibilities

| Team / Role | Responsibility |
| --- | --- |
| DBA | Execute backups/restores, manage Log Shipping jobs, validate database state and synchronization. |
| Application team | Stop application writes, validate connectivity and business transactions, approve service restoration. |
| Windows / Infrastructure | Validate server availability, storage, network, file-share permissions and DNS/alias changes. |
| Change manager | Approve the maintenance window, coordinate checkpoints and record go/no-go decisions. |

## 4. Preconditions and Safety Controls

- Approved change ticket, maintenance window, rollback plan and stakeholder communication are in place.
- A current, tested full database backup and required transaction log backups are available.
- SQL Server Database Engine and SQL Server Agent services are healthy on both servers.
- The Advworks database uses the FULL recovery model and the log backup chain is intact.
- The secondary is synchronized to the latest available log backup before failover.
- Backup, copy and restore folders have sufficient capacity and appropriate SQL Server service-account permissions.
- The DBA has sysadmin or equivalent permissions required for backup, restore and Log Shipping administration.
- Application writes can be stopped and all write-producing jobs, interfaces and integrations are identified.
- Only one server will accept production writes at any time. Split-brain operation is prohibited.
- The application connection string, DNS alias or other endpoint switch has an approved change procedure.
> [!WARNING]
> **CRITICAL DATA-LOSS CONTROL:** For a planned failover, stop all writes and take a final tail-log backup on the current primary using NORECOVERY. Transfer and restore that backup on the secondary before recovering the secondary. If the source server is unavailable and a tail-log backup cannot be taken, the RPO may be greater than zero; document the last log backup successfully restored and obtain business approval.

## 5. Pre-DR Health Checks

### 5.1 Confirm database state and recovery model

Run on both Alpha and Beta. Confirm the expected state for each server.

```sql
SELECT
    @@SERVERNAME AS ServerName,
    name AS DatabaseName,
    state_desc AS DatabaseStatus,
    recovery_model_desc AS RecoveryModel
FROM sys.databases
WHERE name = N'Advworks';
```

Expected: Alpha = ONLINE / FULL. Beta = RESTORING (or STANDBY if configured for read-only access) / FULL.

### 5.2 Check Log Shipping monitor status

Run on the configured Log Shipping monitor or a server with the required monitor metadata:

```sql
EXEC master.dbo.sp_help_log_shipping_monitor;
```

Review last backup, copy and restore times, backup/copy/restore latency, alert status and any threshold violations. Also review SQL Server Agent job history for the backup, copy and restore jobs.

### 5.3 Review recent backup history on Alpha

```sql
SELECT TOP (10)
    database_name,
    backup_start_date,
    backup_finish_date,
    type,
    backup_size / 1048576.0 AS BackupSizeMB
FROM msdb.dbo.backupset
WHERE database_name = N'Advworks'
ORDER BY backup_finish_date DESC;
```

For transaction log backups, backupset.type is L. Confirm the latest backup file is present, readable and has been copied and restored on Beta.

### 5.4 Pre-DR go/no-go checkpoint

| Checkpoint | Expected result | Result / Evidence |
| --- | --- | --- |
| SQL services | Running on Alpha and Beta | [Record] |
| SQL Agent | Running on both servers | [Record] |
| Alpha database | ONLINE / FULL | [Record] |
| Beta database | RESTORING or STANDBY | [Record] |
| Log Shipping jobs | Successful; no unexplained backlog | [Record] |
| Storage and shares | Accessible; sufficient free space | [Record] |
| Application write freeze | Approved and confirmed | [Record] |
| Go/no-go approval | Explicit approval recorded | [Record] |

## 6. Activity 1 – Planned Failover from Alpha to Beta

Objective: Promote Beta to the production Primary for Advworks after applying all available transaction logs from Alpha.

### 6.1 Freeze application writes on Alpha

1. Notify application, infrastructure, operations and business stakeholders that the DR window has started.
1. Put the application into maintenance mode or stop application services.
1. Stop or disable all SQL Agent jobs, ETL processes, integrations and scheduled tasks that write to Advworks.
1. Disconnect or drain application sessions and confirm no new writes are occurring.
1. Record the time at which the write freeze is confirmed.
### 6.2 Take the final tail-log backup on Alpha

Run on Alpha. Replace the sample path with a valid local backup path that has sufficient space and is accessible to the SQL Server service account.

```sql
BACKUP LOG [Advworks]
TO DISK = N'D:\SQLBackup\Advworks_TailLog.trn'
WITH NORECOVERY, CHECKSUM, COMPRESSION, STATS = 10;
```

> [!NOTE]
> **EXPECTED RESULT:** The tail-log backup completes successfully and Alpha.Advworks enters RESTORING state. Do not attempt to bring Alpha online or accept application writes after this point. If the backup fails, stop and reassess; do not proceed as though the final log was captured.

### 6.3 Stop or disable the original Log Shipping schedules

After the final tail-log backup is secured, prevent the original Alpha-to-Beta backup/copy/restore schedules from continuing to run during the role transition. Disable the actual configured jobs; do not assume the illustrative names below are the real job names.

| Server | Job purpose | Action |
| --- | --- | --- |
| Alpha | Log Shipping backup for Advworks | Disable after final tail-log backup |
| Beta | Copy logs from Alpha | Disable |
| Beta | Restore logs from Alpha | Disable |

Record the exact job names and disable times in the change record. Do not delete the jobs.

### 6.4 Transfer and validate the tail-log backup

```sql
Source (Alpha):
D:\SQLBackup\Advworks_TailLog.trn
Destination (Beta):
D:\SQLLogShipping\Alpha\Advworks_TailLog.trn
```

- Copy the file using the approved file-transfer method.
- Confirm the destination file exists and has a non-zero size.
- Compare source and destination file sizes; use a checksum/hash procedure if required by operational policy.
- Confirm the SQL Server service account on Beta can read the destination file.
### 6.5 Restore the final transaction log on Beta

```sql
RESTORE LOG [Advworks]
FROM DISK = N'D:\SQLLogShipping\Alpha\Advworks_TailLog.trn'
WITH NORECOVERY, CHECKSUM, STATS = 10;
```

If this restore fails, do not recover Beta. Investigate the backup chain, file integrity, database identity and restore sequence. The database must remain in a state that can accept the required final log backup.

### 6.6 Recover Advworks on Beta

```sql
RESTORE DATABASE [Advworks] WITH RECOVERY;
```

Confirm Beta.Advworks is ONLINE. Confirm Alpha.Advworks remains RESTORING.

```sql
SELECT
    @@SERVERNAME AS ServerName,
    name AS DatabaseName,
    state_desc AS DatabaseStatus,
    recovery_model_desc AS RecoveryModel
FROM sys.databases
WHERE name = N'Advworks';
```

| Server | Expected database state |
| --- | --- |
| Alpha | RESTORING (old primary; not accepting writes) |
| Beta | ONLINE (new primary) |

### 6.7 Redirect and validate the application on Beta

1. Change the approved application endpoint, DNS alias or connection string to Beta.
1. Start application services only after the DBA confirms Beta is ONLINE.
1. Validate application authentication and database connectivity.
1. Run approved read-only functional checks.
1. Run an approved business test transaction and confirm it commits successfully.
1. Obtain application-owner confirmation before declaring the failover complete.
### 6.8 Optional controlled database write validation

If permitted by the application owner, create a temporary validation table or use an approved existing test object. Do not introduce test objects into a production database without change approval.

```sql
USE [Advworks];
GO
CREATE TABLE dbo.DR_Drill_Validation
(
    ID INT IDENTITY(1,1) PRIMARY KEY,
    TestDescription VARCHAR(200) NOT NULL,
    TestDate DATETIME2(0) NOT NULL
        CONSTRAINT DF_DR_Drill_Validation_TestDate DEFAULT SYSDATETIME(),
    TestServer SYSNAME NOT NULL
        CONSTRAINT DF_DR_Drill_Validation_TestServer DEFAULT @@SERVERNAME
);
GO
INSERT INTO dbo.DR_Drill_Validation (TestDescription)
VALUES ('DR Failover Validation - Beta');
GO
SELECT *
FROM dbo.DR_Drill_Validation;
```

> [!NOTE]
> **FAILOVER CHECKPOINT:** Beta is the only active production writer. Alpha remains unavailable for application writes. Record failover completion time, application outage duration, last restored log time and any observed data gap.

## 7. Activity 2 – Establish Reverse Log Shipping from Beta to Alpha

Objective: After Beta has become the production Primary, establish a valid restore chain on Alpha and configure log shipping in the reverse direction.

> [!WARNING]
> **IMPORTANT TECHNICAL CONTROL:** Do not assume that selecting “secondary database is already initialized” in the Log Shipping wizard is sufficient merely because Alpha is in RESTORING state. The old primary must be a valid database copy on the new primary’s recovery/log chain. Confirm this using the Microsoft role-change procedure and the actual restore history. If Alpha cannot be continued on the Beta log chain, reinitialize Alpha from a fresh full backup of Beta plus subsequent log backups.

### 7.1 Confirm the old primary is ready to become secondary

```sql
-- Run on Alpha
SELECT name, state_desc, recovery_model_desc
FROM sys.databases
WHERE name = N'Advworks';
```

Expected: Alpha.Advworks is RESTORING after the final tail-log restore/recovery transition process. If it is ONLINE, do not simply configure reverse log shipping without first validating the database lineage and preparing it for restores from Beta.

### 7.2 Configure reverse Log Shipping using SSMS

Use the supported Microsoft procedure for changing Log Shipping roles. The exact wizard choices depend on the current configuration and whether the former primary can be used as the new secondary without reinitialization.

1. Connect to Beta in SSMS.
1. Open the Advworks database properties and the Transaction Log Shipping page.
1. Configure Beta as the new Log Shipping primary.
1. Add Alpha as the new secondary server and select the correct secondary database.
1. Select the “secondary database is already initialized” option only after verifying Alpha is on the correct restore chain and is prepared to receive Beta log backups.
1. If initialization is required, take a full backup on Beta, restore it on Alpha WITH NORECOVERY, then configure the subsequent log backup/copy/restore sequence.
1. Configure backup, copy and restore schedules, file locations, retention and alert thresholds according to the approved DR standard.
1. Configure monitoring and alerts; record all generated job names.
### 7.3 Enable and validate reverse Log Shipping jobs

| Server | Job purpose | Action |
| --- | --- | --- |
| Beta | Log Shipping backup for Advworks | Enable after reverse configuration is complete |
| Alpha | Copy logs from Beta | Enable after reverse configuration is complete |
| Alpha | Restore logs from Beta | Enable after reverse configuration is complete |

Run the Log Shipping monitor procedure and inspect SQL Agent job history. Verify that a new transaction log backup is generated on Beta, copied to Alpha and restored successfully. Alpha should remain RESTORING (or STANDBY if that is the chosen design).

### 7.4 Validate reverse synchronization

If approved, insert a validation record on Beta and confirm the corresponding log backup has been copied and restored on Alpha. If Alpha is in NORECOVERY, direct SELECT queries against the database are not possible; validate through restore job history, monitor metadata and restore timestamps.

```sql
-- Run on Beta only, if the validation table was approved and created
USE [Advworks];
GO
INSERT INTO dbo.DR_Drill_Validation (TestDescription)
VALUES ('Reverse Log Shipping Validation - Beta');
GO
```

> [!NOTE]
> **REVERSE LOG SHIPPING CHECKPOINT:** Beta is ONLINE and is the sole production Primary. Alpha is the secondary and is receiving/restoring Beta transaction logs. Do not allow the original Alpha-to-Beta log shipping schedules to run concurrently with the reverse configuration.

## 8. Activity 3 – Planned Failback from Beta to Alpha

Objective: Return production operations to Alpha after reverse Log Shipping has been validated and the business has approved the failback.

### 8.1 Pre-failback checks and approval

- Confirm Beta.Advworks is ONLINE and healthy.
- Confirm reverse backup, copy and restore jobs are successful.
- Confirm Alpha has restored the latest available transaction logs from Beta.
- Confirm no unexplained backup, copy or restore latency or job failures.
- Confirm storage, backup paths, network connectivity and SQL Agent services are healthy.
- Obtain application-owner and change-manager approval to proceed.
### 8.2 Freeze application writes on Beta

1. Notify stakeholders that failback is starting.
1. Put the application into maintenance mode and stop application services.
1. Stop all jobs, integrations and processes that write to Advworks.
1. Disconnect application sessions and confirm that no new writes are being generated.
### 8.3 Take the final tail-log backup on Beta

```sql
BACKUP LOG [Advworks]
TO DISK = N'D:\SQLBackup\Advworks_Failback_TailLog.trn'
WITH NORECOVERY, CHECKSUM, COMPRESSION, STATS = 10;
```

Expected: Beta.Advworks enters RESTORING. If the tail-log backup cannot be completed, stop and assess the recoverable point and potential data loss before continuing.

### 8.4 Stop reverse Log Shipping schedules

| Server | Job purpose | Action |
| --- | --- | --- |
| Beta | Reverse Log Shipping backup | Disable after final tail-log backup |
| Alpha | Copy logs from Beta | Disable |
| Alpha | Restore logs from Beta | Disable |

Disable the actual configured jobs; retain them for audit and troubleshooting.

### 8.5 Transfer and restore the final log on Alpha

```sql
Source (Beta):
D:\SQLBackup\Advworks_Failback_TailLog.trn
Destination (Alpha):
D:\SQLLogShipping\Beta\Advworks_Failback_TailLog.trn
RESTORE LOG [Advworks]
FROM DISK = N'D:\SQLLogShipping\Beta\Advworks_Failback_TailLog.trn'
WITH NORECOVERY, CHECKSUM, STATS = 10;
```

The restore must complete successfully before recovering Alpha. If the restore fails, do not proceed to recovery.

### 8.6 Recover Advworks on Alpha

```sql
RESTORE DATABASE [Advworks] WITH RECOVERY;
```

Confirm Alpha.Advworks is ONLINE and Beta.Advworks remains RESTORING. At this point Alpha is the intended new production Primary.

### 8.7 Re-establish original Log Shipping direction (Alpha to Beta)

Configure or restore the original Log Shipping topology using the supported role-change procedure. Confirm that Beta is a valid secondary on Alpha’s current log chain. If the existing Beta copy cannot continue on the Alpha chain, reinitialize Beta from a full backup of Alpha, restore WITH NORECOVERY, and apply subsequent transaction log backups before enabling the copy and restore schedules.

| Server | Job purpose | Action after role reversal |
| --- | --- | --- |
| Alpha | Log Shipping backup for Advworks | Enable after original direction is correctly configured |
| Beta | Copy logs from Alpha | Enable after original direction is correctly configured |
| Beta | Restore logs from Alpha | Enable after original direction is correctly configured |
| Beta | Reverse backup job | Keep disabled |
| Alpha | Reverse copy/restore jobs | Keep disabled |

### 8.8 Validate application on Alpha

1. Redirect the application endpoint to Alpha using the approved method.
1. Start application services after confirming Alpha.Advworks is ONLINE.
1. Validate authentication, connectivity and core application functions.
1. Execute an approved test transaction and confirm successful commit.
1. Obtain application-owner sign-off.
## 9. Post-DR Validation

| Validation item | Expected final result | Pass / Fail / Evidence |
| --- | --- | --- |
| Alpha database | Advworks ONLINE | [Record] |
| Beta database | Advworks RESTORING or STANDBY | [Record] |
| Alpha backup job | Successful | [Record] |
| Beta copy job | Successful | [Record] |
| Beta restore job | Successful | [Record] |
| Log Shipping latency | Within approved thresholds | [Record] |
| Pending log backups | None unexplained | [Record] |
| SQL Agent jobs | No unexplained failures | [Record] |
| Application endpoint | Points to Alpha | [Record] |
| Application read/write tests | Successful | [Record] |
| DR validation records | Verified and cleaned up per change | [Record] |
| Stakeholder sign-off | Received | [Record] |

## 10. Final Expected Configuration

| Parameter | Before DR | After failover | After failback |
| --- | --- | --- | --- |
| Primary server | Alpha | Beta | Alpha |
| Primary database | Advworks | Advworks | Advworks |
| Secondary server | Beta | Alpha | Beta |
| Secondary database | Advworks | Advworks | Advworks |
| Primary state | ONLINE | ONLINE | ONLINE |
| Secondary state | RESTORING / STANDBY | RESTORING / STANDBY | RESTORING / STANDBY |
| Log flow | Alpha → Beta | Beta → Alpha | Alpha → Beta |

## 11. Operational Considerations and Common Failure Points

### 11.1 RPO and transaction loss

Log Shipping is asynchronous. In an unplanned outage, transactions not included in a log backup that has reached the secondary may be lost. Record the last successful log backup and restore timestamps. During a planned transition, use a final tail-log backup whenever possible.

### 11.2 Log chain and initialization

A secondary database can only continue restoring transaction logs that belong to a compatible restore sequence. Do not assume that RESTORING state alone proves that the database can accept logs from the new primary. Reinitialize from a full backup and subsequent log backups if required.

### 11.3 Server-level objects

Log Shipping transfers database transaction logs; it does not automatically synchronize server-level objects or all instance configuration. Validate the following separately:

- SQL logins and SIDs
- SQL Agent jobs and schedules
- Linked servers
- Credentials and proxies
- Database Mail profiles and operators
- Server-level permissions and configuration
- Certificates, keys and encryption dependencies
- SSIS packages, external jobs and file-system dependencies
- Application connection strings, DNS aliases and firewall rules
### 11.4 Prevent split-brain

Only one server may accept production writes at a time. Keep the old primary fenced from application traffic until it has been safely prepared as the secondary. Do not independently recover and open both copies for production use.

### 11.5 Cleanup

Remove temporary validation data only through the approved change process. If the validation table is shipped to the secondary, allow the cleanup transaction to be backed up, copied and restored. Retain backup files and job history according to the organization’s retention and audit policies.

## 12. DR Execution Record

| Activity | Start time | End time | Duration | Status / Notes |
| --- | --- | --- | --- | --- |
| Pre-DR health checks |  |  |  |  |
| Final log backup on Alpha |  |  |  |  |
| Failover Alpha → Beta |  |  |  |  |
| Application validation on Beta |  |  |  |  |
| Reverse Log Shipping setup |  |  |  |  |
| Reverse synchronization validation |  |  |  |  |
| Final log backup on Beta |  |  |  |  |
| Failback Beta → Alpha |  |  |  |  |
| Original Log Shipping validation |  |  |  |  |
| Application validation on Alpha |  |  |  |  |

## 13. DR Metrics and Results

| Metric | Recorded value |
| --- | --- |
| Failover start / completion time | [Record] |
| Application outage during failover | [Record] |
| Observed failover RTO | [Record] |
| Observed failover RPO / last restored log | [Record] |
| Failback start / completion time | [Record] |
| Application outage during failback | [Record] |
| Observed failback RTO | [Record] |
| Observed failback RPO / last restored log | [Record] |
| Overall result | PASS / FAIL / PARTIAL |
| Exceptions / incidents | [Record] |

## 14. Go / No-Go and Sign-off

| Checkpoint | Name | Decision / Signature | Date / Time |
| --- | --- | --- | --- |
| DBA execution complete |  |  |  |
| Application validation complete |  |  |  |
| Infrastructure validation complete |  |  |  |
| Business / application owner approval |  |  |  |
| Change manager closure |  |  |  |

## 15. Microsoft Documentation

- About SQL Server Log Shipping – https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/about-log-shipping-sql-server
- Fail Over to a Log Shipping Secondary – https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/fail-over-to-a-log-shipping-secondary-sql-server
- Change Roles Between Primary and Secondary Log Shipping Servers – https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/change-roles-between-primary-and-secondary-log-shipping-servers-sql-server
- Configure Log Shipping – https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/configure-log-shipping-sql-server
---
**END OF SOP**
