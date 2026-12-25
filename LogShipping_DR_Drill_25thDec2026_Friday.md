# **SQL Server Log Shipping – Disaster Recovery Drill SOP**

**Activity:** Planned Failover and Failback between Primary and Secondary SQL Servers

## **DR Environment Details**

Original Primary

**Server:** Alpha

**Database:** Advworks

Original Secondary

**Server:** Beta

**Database:** Advworks

**Initial configuration**

Alpha (Advworks) → Beta (Advworks)

**After failover**

Beta (Advworks) becomes Primary.

Alpha (Advworks) becomes Secondary.

**After failback**

Alpha (Advworks) becomes Primary again.

Beta (Advworks) becomes Secondary again.

## **1. Objective**

The objective of this Disaster Recovery (DR) drill is to validate SQL Server Log Shipping functionality and demonstrate controlled role switching between the Primary and Secondary SQL Server instances.

The activity covers:

1. Pre-DR health checks.
2. Synchronization of transaction log backups.
3. Planned failover from Alpha to Beta.
4. Application connectivity validation on Beta.
5. Reverse log shipping configuration (Beta to Alpha).
6. Synchronization after failover.
7. Planned failback from Beta to Alpha.
8. Post-failback validation.
9. Final DR documentation and sign-off.

**Important:** SQL Server Log Shipping does not provide automatic failover. Failover and failback require manual DBA intervention.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **2. DR Activity – High-Level Architecture**

**Phase 1 – Normal Production**

**ALPHA – PRIMARY**

Advworks (ONLINE)

Backup → Copy → Restore

**BETA – SECONDARY**

Advworks (NORECOVERY)

**Phase 2 – After Failover**

**BETA – NEW PRIMARY**

Advworks (ONLINE)

Reverse Log Shipping

**ALPHA – NEW SECONDARY**

Advworks (NORECOVERY)

**Phase 3 – After Failback**

**ALPHA – PRIMARY**

Advworks (ONLINE)

Log Shipping Restored

**BETA – SECONDARY**

Advworks (NORECOVERY)

## **3. Pre-DR Activity – Health Checks**

**Execution location:** Alpha and Beta

Before starting the DR activity, confirm the following.

| Checkpoint               | Expected result            |
| ------------------------ | -------------------------- |
| SQL Server services      | Running on both servers    |
| SQL Server Agent         | Running on both servers    |
| Database recovery model  | FULL                       |
| Log Shipping backup job  | Successful                 |
| Log Shipping copy job    | Successful                 |
| Log Shipping restore job | Successful                 |
| Database synchronization | No outstanding log backups |
| Disk space               | Sufficient on both servers |
| Backup location          | Accessible                 |
| Network connectivity     | Working between servers    |
| Application connectivity | Verified                   |

### **Step 3.1 – Verify database status**

Execute on Alpha and Beta:

```sql
SELECT
    @@SERVERNAME AS ServerName,
    name AS DatabaseName,
    state_desc AS DatabaseStatus,
    recovery_model_desc AS RecoveryModel
FROM sys.databases
WHERE name = 'Advworks';
```

Expected:

- Alpha: ONLINE / FULL.
- Beta: RESTORING or STANDBY / FULL.

### **Step 3.2 – Check Log Shipping status**

Execute on Alpha:

```sql
EXEC master.dbo.sp_help_log_shipping_monitor;
```

Check:

- Last backup time.
- Last copy time.
- Last restore time.
- Backup latency.
- Copy latency.
- Restore latency.

Also check the SQL Server Agent job history on both servers.

### **Step 3.3 – Verify the latest transaction log backup**

Execute on Alpha:

```sql
SELECT TOP 10
    database_name,
    backup_start_date,
    backup_finish_date,
    type,
    backup_size / 1024 / 1024 AS BackupSizeMB
FROM msdb.dbo.backupset
WHERE database_name = 'Advworks'
ORDER BY backup_finish_date DESC;
```

Confirm that the latest transaction log backups have been copied and restored on Beta.

**Checkpoint:** Obtain approval from the application and infrastructure teams before proceeding.

## **4. Activity 1 – Planned Failover (Alpha → Beta)**

Change window required

**Objective:** Move production database operations from Alpha to Beta without losing transactions that have been successfully backed up and transferred.

### **Step 4.1 – Stop application activity on Alpha**

1. Inform the application team about the DR activity.
2. Stop application services or put the application into maintenance mode.
3. Stop SQL Agent jobs and integrations that write to Advworks, where applicable.
4. Confirm that no new transactions are being generated.
5. Confirm that application users are disconnected.

### **Step 4.2 – Execute final transaction log backup on Alpha**

Execute on Alpha:

```sql
BACKUP LOG [Advworks]
TO DISK = 'D:\SQLBackup\Advworks_TailLog.trn'
WITH
    NORECOVERY,
    CHECKSUM,
    COMPRESSION,
    STATS = 10;
```

**Important:**

- `NORECOVERY` puts Alpha's Advworks database into the RESTORING state.
- The database becomes unavailable for normal application access.
- This captures the remaining transaction log, provided the database and storage are accessible.
- If Alpha has suffered a failure and a tail-log backup cannot be obtained, the transactions not present in the latest available log backups may be lost.

### **Step 4.3 – Disable existing Log Shipping jobs**

On Alpha and Beta, open:

SQL Server Management Studio → SQL Server Agent → Jobs.

Disable the following jobs:

| Server | Job                      |
| ------ | ------------------------ |
| Alpha  | LSBackup_Advworks        |
| Beta   | LSCopy_Alpha_Advworks    |
| Beta   | LSRestore_Alpha_Advworks |

These are illustrative job names. Use the actual names generated by your Log Shipping configuration.

Do not delete the jobs. Disable them temporarily.

### **Step 4.4 – Copy final transaction log backup to Beta**

Copy:

```plaintext
Source:
D:\SQLBackup\Advworks_TailLog.trn

Destination:
D:\SQLLogShipping\Alpha\Advworks_TailLog.trn
```

Verify:

- File copied successfully.
- File size is non-zero.
- SQL Server service account can access the backup file.

### **Step 4.5 – Restore final transaction log backup on Beta**

Execute on Beta:

```sql
RESTORE LOG [Advworks]
FROM DISK =
'D:\SQLLogShipping\Alpha\Advworks_TailLog.trn'
WITH NORECOVERY, CHECKSUM, STATS = 10;
```

If successful, Beta is synchronized with the final transaction log backup from Alpha.

### **Step 4.6 – Recover the database on Beta**

Execute on Beta:

```sql
RESTORE DATABASE [Advworks]
WITH RECOVERY;
```

Failover completed

The Advworks database on Beta should now be ONLINE.

Verify:

```sql
SELECT
    @@SERVERNAME AS ServerName,
    name AS DatabaseName,
    state_desc AS DatabaseStatus
FROM sys.databases
WHERE name = 'Advworks';
```

Expected:

| Server | Database | Status    |
| ------ | -------- | --------- |
| Alpha  | Advworks | RESTORING |
| Beta   | Advworks | ONLINE    |

### **Step 4.7 – Application connectivity validation on Beta**

Perform the following tests:

1. Update the application connection string or DNS alias to point to Beta.
2. Start application services.
3. Validate application login.
4. Validate database connectivity.
5. Execute application read operations.
6. Execute an approved test transaction.
7. Confirm that the test transaction is committed successfully.
8. Validate application functionality with the application team.

### **Step 4.8 – Verify database writes on Beta**

Execute on Beta:

```sql
USE [Advworks];
GO

CREATE TABLE dbo.DR_Drill_Validation
(
    ID INT IDENTITY(1,1) PRIMARY KEY,
    TestDescription VARCHAR(200),
    TestDate DATETIME DEFAULT GETDATE(),
    TestServer SYSNAME DEFAULT @@SERVERNAME
);
GO

INSERT INTO dbo.DR_Drill_Validation
    (TestDescription)
VALUES
    ('DR Failover Validation - Beta');
GO

SELECT *
FROM dbo.DR_Drill_Validation;
```

This confirms that Beta is accepting database writes.

**Checkpoint:** Beta is now the active production database server.

## **5. Activity 2 – Configure Reverse Log Shipping (Beta → Alpha)**

Initial role change

This is a critical activity.

After the first failover, Beta becomes the new Primary. You must configure reverse Log Shipping to synchronize future transactions from Beta back to Alpha.

### **Step 5.1 – Validate Alpha database state**

Execute on Alpha:

```sql
SELECT
    name,
    state_desc,
    recovery_model_desc
FROM sys.databases
WHERE name = 'Advworks';
```

Expected:

```plaintext
Advworks | RESTORING | FULL
```

Because Alpha received the final transaction log backup using `NORECOVERY`, it can be used as the initialized secondary, provided the database remains on the compatible restore chain.

### **Step 5.2 – Configure reverse Log Shipping using SSMS**

Connect to Beta using SSMS.

Navigate to:

1. Databases.
2. Right-click Advworks.
3. Select Properties.
4. Select Transaction Log Shipping.
5. Enable this database as a primary database in a log shipping configuration.
6. Configure the transaction log backup settings.
7. Add Alpha as the secondary server.
8. Select the existing secondary database: Advworks.

**Secondary database initialization setting:**

Select:

`No, the secondary database is initialized.`

Use this only when Alpha has been correctly synchronized through the final log backup from the original Primary and is ready to receive subsequent log backups from Beta.

Configure:

| Setting              | Value              |
| -------------------- | ------------------ |
| New Primary Server   | Beta               |
| New Primary Database | Advworks           |
| New Secondary Server | Alpha              |
| Secondary Database   | Advworks           |
| Backup Schedule      | As per DR policy   |
| Copy Schedule        | As per DR policy   |
| Restore Schedule     | As per DR policy   |
| Restore Mode         | No Recovery        |
| Monitor Server       | As per environment |

Complete the wizard and verify that the reverse Log Shipping jobs are created.

Microsoft documents this initial role change procedure in [Change Roles Between Primary and Secondary Log Shipping Servers](https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/change-roles-between-primary-and-secondary-log-shipping-servers-sql-server?utm_source=chatgpt.com).

### **Step 5.3 – Enable reverse Log Shipping jobs**

On Beta:

\- Enable the Log Shipping backup job.

On Alpha:

- Enable the Log Shipping copy job.
- Enable the Log Shipping restore job.

### **Step 5.4 – Validate reverse Log Shipping**

On Beta:

```sql
EXEC master.dbo.sp_help_log_shipping_monitor;
```

Verify the backup operation.

On Alpha:

Check SQL Server Agent job history for successful copy and restore operations.

Verify database status:

```sql
SELECT
    name,
    state_desc
FROM sys.databases
WHERE name = 'Advworks';
```

Expected:

| Server | Database | Status    |
| ------ | -------- | --------- |
| Beta   | Advworks | ONLINE    |
| Alpha  | Advworks | RESTORING |

### **Step 5.5 – Validate transactions from Beta to Alpha**

On Beta:

```sql
USE Advworks;
GO

INSERT INTO dbo.DR_Drill_Validation
    (TestDescription)
VALUES
    ('Reverse Log Shipping Validation - Beta');
GO
```

Wait for the transaction log backup, copy and restore jobs to complete.

On Alpha, if the database is in NORECOVERY mode, you cannot query the table directly.

Instead, verify successful log restore through:

- SQL Agent restore job history.
- Log Shipping monitor.
- Last restored file and restore timestamp.

**Checkpoint:** Reverse Log Shipping is operational.

## **6. Activity 3 – Planned Failback (Beta → Alpha)**

**Objective:** Return production database operations from Beta to the original Primary server Alpha.

**Precondition:** Reverse Log Shipping must be working successfully from Beta to Alpha.

### **Step 6.1 – Pre-failback health checks**

On Beta, verify:

- Advworks is ONLINE.
- Backup job is successful.
- Alpha copy job is successful.
- Alpha restore job is successful.
- No pending transaction log backups.
- No backup or restore failures.
- Alpha has sufficient disk space.

On Alpha, verify that the latest transaction log backups have been restored.

Obtain application and infrastructure team approval before proceeding.

### **Step 6.2 – Stop application activity on Beta**

1. Inform the application team.
2. Put the application into maintenance mode.
3. Stop application services.
4. Stop SQL Agent jobs and integrations that write to Advworks.
5. Disconnect application users.
6. Confirm no further transactions are being generated.

### **Step 6.3 – Take final transaction log backup on Beta**

Execute on Beta:

```sql
BACKUP LOG [Advworks]
TO DISK = 'D:\SQLBackup\Advworks_Failback_TailLog.trn'
WITH
    NORECOVERY,
    CHECKSUM,
    COMPRESSION,
    STATS = 10;
```

This captures the final transaction log on Beta and places its database into the RESTORING state.

### **Step 6.4 – Disable reverse Log Shipping jobs**

Disable the following jobs:

| Server | Job                     |
| ------ | ----------------------- |
| Beta   | LSBackup_Advworks       |
| Alpha  | LSCopy_Beta_Advworks    |
| Alpha  | LSRestore_Beta_Advworks |

Use the actual job names from your environment.

### **Step 6.5 – Copy the final transaction log backup to Alpha**

Copy:

```plaintext
Source:
D:\SQLBackup\Advworks_Failback_TailLog.trn

Destination:
D:\SQLLogShipping\Beta\Advworks_Failback_TailLog.trn
```

Validate that the backup file is accessible from Alpha.

### **Step 6.6 – Restore the final transaction log backup on Alpha**

Execute on Alpha:

```sql
RESTORE LOG [Advworks]
FROM DISK =
'D:\SQLLogShipping\Beta\Advworks_Failback_TailLog.trn'
WITH NORECOVERY, CHECKSUM, STATS = 10;
```

At this stage, Alpha has received the final transaction log from Beta.

### **Step 6.7 – Recover Advworks on Alpha**

Execute on Alpha:

```sql
RESTORE DATABASE [Advworks]
WITH RECOVERY;
```

Failback completed

The original Primary database on Alpha should now be ONLINE.

Verify:

```sql
SELECT
    @@SERVERNAME AS ServerName,
    name AS DatabaseName,
    state_desc AS DatabaseStatus
FROM sys.databases
WHERE name = 'Advworks';
```

Expected:

| Server | Database | Status    |
| ------ | -------- | --------- |
| Alpha  | Advworks | ONLINE    |
| Beta   | Advworks | RESTORING |

### **Step 6.8 – Switch Log Shipping roles back**

Now switch the existing Log Shipping configuration back to its original direction.

| Server | Job                      | Action        |
| ------ | ------------------------ | ------------- |
| Alpha  | LSBackup_Advworks        | Enable        |
| Beta   | LSCopy_Alpha_Advworks    | Enable        |
| Beta   | LSRestore_Alpha_Advworks | Enable        |
| Beta   | LSBackup_Advworks        | Keep disabled |
| Alpha  | LSCopy_Beta_Advworks     | Keep disabled |
| Alpha  | LSRestore_Beta_Advworks  | Keep disabled |

Do not enable both backup directions simultaneously for the same database.

### **Step 6.9 – Validate Log Shipping after failback**

On Alpha:

```sql
EXEC master.dbo.sp_help_log_shipping_monitor;
```

Verify:

- Backup job successful.
- Latest backup file generated.
- Copy job successful on Beta.
- Restore job successful on Beta.
- No restore failures.

On Beta:

```sql
SELECT
    name,
    state_desc,
    recovery_model_desc
FROM sys.databases
WHERE name = 'Advworks';
```

Expected:

```plaintext
Advworks | RESTORING | FULL
```

### **Step 6.10 – Application validation on Alpha**

1. Change the application connection string or DNS alias back to Alpha.
2. Start application services.
3. Validate application connectivity.
4. Execute read operations.
5. Execute an approved test transaction.
6. Confirm successful commit.
7. Validate application functionality.
8. Obtain application team confirmation.

**Checkpoint:** Original Primary Alpha is back in production, and Beta is operating as the Secondary.

## **7. Post-DR Validation Checklist**

Complete this checklist after failback.

**DR validation progress**

# **0/13**

Alpha Advworks database is ONLINE

Beta Advworks database is RESTORING or STANDBY

Alpha Log Shipping backup job is successful

Beta Log Shipping copy job is successful

Beta Log Shipping restore job is successful

No pending transaction log backups

No SQL Agent job failures

No Log Shipping threshold alerts

Application connectivity validated on Alpha

Application read/write transactions validated

DR test transactions verified

Application team sign-off received

DR documentation updated

Reset checklist

## **8. DR Activity – Expected Final Configuration**

| Parameter            | Before DR    | After Failover | After Failback |
| -------------------- | ------------ | -------------- | -------------- |
| Primary Server       | Alpha        | Beta           | Alpha          |
| Primary Database     | Advworks     | Advworks       | Advworks       |
| Secondary Server     | Beta         | Alpha          | Beta           |
| Secondary Database   | Advworks     | Advworks       | Advworks       |
| Primary DB State     | ONLINE       | ONLINE         | ONLINE         |
| Secondary DB State   | RESTORING    | RESTORING      | RESTORING      |
| Log Backup Direction | Alpha → Beta | Beta → Alpha   | Alpha → Beta   |

## **9. Important DBA Considerations**

These are important operational points for a production DR drill.

**1. Transaction data loss**

Log Shipping is asynchronous. If the original primary fails unexpectedly, transactions that have not been backed up or transferred may be lost. During a planned failover, synchronize the secondary and transfer the tail-log backup whenever possible.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



**2. Database initialization**

The reverse Log Shipping setup should use the already-initialized secondary only when the restore chain is compatible. If Alpha is damaged, unavailable, or cannot continue the restore chain, reinitialize it using a full backup of Beta followed by the necessary log backups, leaving Alpha in NORECOVERY.

**3. SQL Server logins and jobs**

Log Shipping synchronizes database transactions, not server-level objects. Validate or synchronize:

- SQL Server logins and SIDs.
- SQL Agent jobs.
- Linked servers.
- Credentials and proxies.
- Database Mail.
- Server-level permissions.
- Application connection strings.
- Certificates and encryption dependencies.

**4. Application connectivity**

Use a DNS alias or controlled connection-string change where possible. Validate the application connection before declaring the DR activity successful.

**5. Avoid split-brain operations**

Never allow applications to write independently to both Alpha and Beta. Only one server should be the active production Primary at any point.

**6. Test database cleanup**

After completing the drill, remove the test records or validation table through the normal change process. Allow the cleanup transaction to be shipped back to the secondary.

## **10. DR Drill Execution Report Template**

Use this table to record actual execution details during the DR activity.

| Activity                         | Start Time | End Time | Status |
| -------------------------------- | ---------- | -------- | ------ |
| Pre-DR health checks             |            |          |        |
| Final log backup on Alpha        |            |          |        |
| Failover Alpha → Beta            |            |          |        |
| Application validation on Beta   |            |          |        |
| Reverse Log Shipping setup       |            |          |        |
| Reverse synchronization          |            |          |        |
| Final log backup on Beta         |            |          |        |
| Failback Beta → Alpha            |            |          |        |
| Application validation on Alpha  |            |          |        |
| Original Log Shipping validation |            |          |        |

### **DR metrics to capture**

| Metric                      | Actual Value |
| --------------------------- | ------------ |
| Total failover duration     |              |
| Application downtime        |              |
| Failover RTO                |              |
| Failover RPO                |              |
| Total failback duration     |              |
| Failback RTO                |              |
| Data synchronization status |              |
| Overall DR result           | Pass / Fail  |

## **11. Official Microsoft Technical References**

These Microsoft documents are useful when preparing the DBA implementation and change-management documentation.

1. [Fail Over to a Log Shipping Secondary](https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/fail-over-to-a-log-shipping-secondary-sql-server?view=sql-server-ver16\) – Manual failover procedure.
2. [Change Roles Between Primary and Secondary Log Shipping Servers](https://learn.microsoft.com/sql/database-engine/log-shipping/change-roles-between-primary-and-secondary-log-shipping-servers-sql-server?WT.mc_id=studentamb_165290\) – Initial role change and subsequent role swapping.
3. [Configure Log Shipping](https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/configure-log-shipping-sql-server?view=sql-server-2017\) – Configuration and initialization.
4. [About SQL Server Log Shipping](https://learn.microsoft.com/en-us/Sql/database-engine/log-shipping/about-log-shipping-sql-server?view=sql-server-2017\) – Architecture and operational concepts.

## **12. Final Expected Outcome**

DR drill successful

At the end of the activity:

- Alpha must be the original production Primary.
- Beta must be the Secondary.
- Advworks must be ONLINE on Alpha.
- Advworks must be RESTORING or STANDBY on Beta.
- Log Shipping must be functioning from Alpha to Beta.
- Application connectivity must be restored to Alpha.
- All DR test results must be documented.

**My DBA recommendation:** Execute this first in a non-production environment using the same SQL Server versions, recovery settings, backup paths and SQL Agent job configuration as production. Also, distinguish between a planned DR drill and an actual disaster recovery scenario: in an actual disaster, the original Primary may not be available for a tail-log backup, so the achievable RPO can be different.
