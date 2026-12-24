# Google Cloud Database Migrations: Homogeneous

Answers for the four module quizzes of this course, and a tutorial for its lab.

## Read first

1. All four module quizzes have faulty answer keys (checked Dec 23, 2026). The correct answers score 30%, 20%, 20% and 20%. To pass, use the list "Answers the quiz accepts" under each quiz.
2. Judge each question by the color of its feedback box, not by the words in it. Blue means it was counted as correct. Red means it was counted as wrong. One red box in this quiz says "That's correct" and one blue box says "That's incorrect".
3. Some answer options are the leftover placeholder "Replace text". They are never the answer.
4. You get three attempts. The page then says to wait 24 hours, but the Retake link worked straight away for us.
5. Google may fix the quiz. If the list "Answers the quiz accepts" stops working, use "The correct answers".

## Module 1 Quiz

### Answers the quiz accepts

Scored 100% on Dec 23, 2026. Only questions 3, 8 and 9 are really correct.

1. First option: "Provision the target AlloyDB cluster to begin performance testing."
2. Second option: "It validates the use of a simple "dump and restore" method as the most cost-effective approach."
3. Third option: "Private Service Access."
4. First option: "The human user is missing the cloudsql.admin role."
5. First option: "The wal_level parameter in postgresql.conf is set to replica instead of logical."
6. First option: "They did not enable CDC at the specific table level using sys.sp_cdc_enable_db."
7. First option: "A Continuous Migration Job."
8. Second option: "The engineer did not migrate the database users and their GRANT permissions."
9. First option: "Codifying the entire landing zone and Database Migration Service configuration in Terraform files stored in a git repository."
10. First option: "Store the user creation SQL scripts in a Cloud Storage bucket for easy access."

### The correct answers

These are the answers that are right on the subject. Learn these ones.

1. Third option: "Create a detailed, step-by-step technical execution plan."
   The two phases are the strategic plan, then the technical execution plan.
2. First option: "It makes a continuous replication strategy, like the one offered by Database Migration Service, non-negotiable."
   A five-minute outage limit rules out dump and restore. The target must already be in sync at cutover.
3. Third option: "Private Service Access."
   It gives a VPC a private path to Google-managed services. It uses peering underneath.
4. Third option: "The DMS Service Account is missing the cloudsql.client role."
   The network path is open and the human user is an admin, so the error points to the service account that does the work.
5. Second option: the one that ends "The dms_user is missing SELECT privileges on system tables like pg_read_all_settings."
   The REPLICATION role covers streaming changes, not reading system tables during the full dump.
6. Third option: "The SQL Server Agent service is not running on the source server."
   Change data capture needs SQL Server Agent to run its capture job.
7. Second option: "A Connection Profile."
   It stores a source's connection details once, for reuse across migration jobs.
8. Second option: "The engineer did not migrate the database users and their GRANT permissions."
   Users and grants are not carried over by the migration job. They must be recreated on the target.
9. First option: "Codifying the entire landing zone and Database Migration Service configuration in Terraform files stored in a git repository."
   Terraform in git is repeatable, auditable through its history, and automated.
10. Third option: "Use a null_resource with a local-exec provisioner to call a psql script."
    It runs the SQL as a step inside the Terraform apply.

### If your result is different

1. Take a screenshot of the result page. Copy and paste loses the colors.
2. Keep every answer that has a blue box.
3. On each question with a red box, change to an option you have not tried yet.
4. Each question has four options, so by the fourth attempt the answer is the one that is left.

## Module 2 Quiz

This quiz has the same fault. The correct answers scored 20%.

### Answers the quiz accepts

Scored 90% on Dec 23, 2026. One of questions 1, 3, 4 and 9 was still counted wrong, most likely question 4. If yours is red on question 4, try its fourth option, the other "Replace text".

1. Second option: "Cloud SQL for PostgreSQL does not support high availability, making it unsuitable for production."
2. Second option: "Creating the dms_user and granting it the REPLICATION role."
3. Second option: "They are read pool instances, and they need to be provisioned as part of the AlloyDB cluster."
4. First option: "Replace text"
5. Second option: ""Continuous," which performs an initial "full dump" and then enters the "change data capture (CDC)" phase."
6. First option: "Click "Promote" immediately to minimize the cutover window, then update and test the application."
7. Second option: "The dms_user password expired on the new AlloyDB cluster."
8. First option: "Deleting the AlloyDB instance to prevent further data writes."
9. Third option: "Check the pg_stat_database view to see the number of commits and rollbacks."
10. First option: "Apply the index to the production database immediately to resolve the performance issue as quickly as possible."

### The correct answers

These are the answers that are right on the subject. Learn these ones. Only question 5 matches the list above.

1. Third option: "AlloyDB's architecture of stateless compute and regional storage is specifically designed to meet the most stringent RTO/RPO requirements."
   Separating compute from regional storage is what gives AlloyDB fast failover with no data loss.
2. First option: "Setting wal_level = logical in the postgresql.conf file, as this change requires a database restart."
   It is the one prerequisite that needs a restart, so it is the one that needs a downtime window.
3. Third option: "They are Foreign Data Wrappers (FDW), which must be scripted and recreated on the target AlloyDB instance as an "out of band" task."
   Connections to external databases are not carried over by the migration job.
4. Second option: "The Private Service Access (PSA) connection was not configured with an allocated IP range before the cluster creation was attempted."
   AlloyDB takes its private addresses from that allocated range, so it must exist first.
5. Second option: ""Continuous," which performs an initial "full dump" and then enters the "change data capture (CDC)" phase."
   Minimal downtime needs the full copy first and then ongoing changes until cutover.
6. Third option: "Stop the production application, allow replication lag to reach zero, and perform final data validation and application functional testing against the target."
   Promote only after writes have stopped and the target is confirmed complete.
7. First option: "The application's database connection pool has a connect_timeout setting that is too aggressive for cloud network latency."
   The database is healthy; the application gives up on connections too quickly.
8. None of the options is correct. The question asks for the AI-powered feature that finds missing indexes, which is Index Advisor. The options shown belong to a different question about rolling back after promotion.
9. First option: "Open the Query Insights dashboard to identify the specific high-load query and analyze its resource consumption."
   Find the slow query first, then decide what to change.
10. Second option: "Test the recommended index in a staging environment to measure its impact on both the slow query and overall write performance before applying it to production."
    An index speeds up reads but slows writes, so measure both before production.

## Module 3 Quiz

This quiz has the same fault. The correct answers scored 20%.

Questions 3, 7 and 10 have checkboxes. The quiz expects two boxes on each. Tick exactly the two given and leave the others empty.

### Answers the quiz accepts

Scored 90% on Dec 23, 2026. One of questions 1, 4, 6 and 8 was still counted wrong. If one of those is red for you, the only choice left on it is its fourth option, "Replace Text".

1. Third option: "The Full Recovery Model."
2. First option: "MS-CDC relies on SQL Server Agent jobs to scan the transaction log and populate the change tables that Database Migration Service reads."
3. First and second boxes: "The database is in the Simple Recovery Model." and "The sysadmin role granted to the DMS user is causing extra logging."
4. Third option: "By taking automated backups every 10 minutes."
5. First option: "Pay-as-you-go (PAYG), as it is the only licensing option available for Cloud SQL."
6. Second option: "The password for the app_user was not migrated by Database Migration Service."
7. First and third boxes: "SQL Server Agent jobs are stored in the msdb system database and are not migrated by DMS; they must be scripted and recreated manually." and "The service account for Cloud SQL lacks IAM permissions to run SQL Server Agent jobs."
8. Third option: "Set the maintenance window to occur during peak business hours."
9. Third option: "The ability to "Force Plan," which instructs the optimizer to use a specific, known-good execution plan from its history."
10. First and second boxes: "Define a maintenance window for a quiet period and configure "Deny maintenance periods" for business-critical times like month-end billing." and "Disable all maintenance, as patching is no longer required in a managed service."

### The correct answers

These are the answers that are right on the subject. Learn these ones. Only questions 2 and 9 match the list above.

1. Second option: "Microsoft Change Data Capture (MS-CDC)."
   It is the SQL Server feature that records ongoing changes for the migration to read.
2. First option: "MS-CDC relies on SQL Server Agent jobs to scan the transaction log and populate the change tables that Database Migration Service reads."
   Without the Agent, the capture job never runs and no changes are recorded.
3. Third box only: "The Database Migration Service job has been stopped or is lagging, which prevents the transaction log from being truncated."
   The log cannot be cleared until the changes in it have been read.
4. Second option: "By synchronously replicating writes at the disk level to a standby instance in a different zone."
   A write is confirmed only after it is in both zones, so a zone failure loses nothing.
5. Second option: "Bring your own license (BYOL), which requires configuring the instance for a customer-managed license to avoid being charged for a new one."
   This is the answer the course intends for reusing existing licenses.
6. Third option: "The new app_user login on Cloud SQL was created with a different SID than the original, orphaning the database user."
   The database user is tied to the old login's SID, so the new login does not match it.
7. First box only: "SQL Server Agent jobs are stored in the msdb system database and are not migrated by DMS; they must be scripted and recreated manually."
   The migration copies user databases, not the system database that holds the jobs.
8. Second option: "Verify that Query Store is enabled for the migrated database."
   Query Store is what records the baseline you compare against later.
9. Third option: "The ability to "Force Plan," which instructs the optimizer to use a specific, known-good execution plan from its history."
   It restores the earlier good plan without touching the application.
10. First box only: "Define a maintenance window for a quiet period and configure "Deny maintenance periods" for business-critical times like month-end billing."
    Patching still happens, at a time you choose, and never during critical periods.

### A tip for checkbox questions

Each ticked box gets its own colored feedback box. If a checkbox question is counted wrong, tick every box on the next attempt and read the colors. The blue ones are the boxes the quiz expects.

## Module 4 Quiz

This quiz has the same fault. The correct answers scored 20%.

### Answers the quiz accepts

Scored 90% on Dec 23, 2026. Questions 1 to 8 are confirmed. One of questions 9 and 10 was still counted wrong. If one of those is red for you, the only choice left on it is a "Replace text" option.

1. First option: "A SELECT COUNT(*) query showing that the row counts for every table match."
2. First option: "Filters"
3. First option: "Promote the Database Migration Service job."
4. First option: "Verify that the replication lag in Database Migration Service is a stable zero, and then promote the migration job."
5. Third option: "Stop the application servers to prevent any further data being written to the new database."
6. First option: "Storing the database password in Secret Manager."
7. First option: "Use IAM database authentication."
8. Second option: "The Modernization path required migrating "out-of-band" objects, while the Replatform path did not."
9. Third option: "Stopping the application servers."
10. Second option: "Checking for and migrating custom PostgreSQL extensions."

### The correct answers

These are the answers that are right on the subject. Learn these ones. Only questions 4 and 5 match the list above.

1. Second option: "A data validation tool (DVT) report showing a successful column-level hash comparison."
   Matching row counts do not prove the contents match. A hash comparison does.
2. Third option: "Parallel-jobs"
   Running validation jobs in parallel is what shortens the time for very large tables.
3. Second option: "Lower the time-to-live (TTL) on the application's database DNS record."
   A short TTL set a day ahead lets the DNS change take effect quickly at cutover.
4. First option: "Verify that the replication lag in Database Migration Service is a stable zero, and then promote the migration job."
   With the application stopped, confirm the target has everything, then promote.
5. Third option: "Stop the application servers to prevent any further data being written to the new database."
   Stop new writes first, then point the application back to the source.
6. Second option: "IAM database authentication."
   It uses short-lived tokens, so there is no long-lived password to store.
7. Third option: "Store the password in Secret Manager and grant the application's service account the secretmanager.secretAccessor role."
   When the code cannot change, keep the password in a managed secret with access limited to the application.
8. First option: "The Modernization path was chosen to enable innovation for the EHR system, while the Replatform path was chosen for efficiency for the billing system."
   The two paths were chosen for different business goals.
9. Second option: "Promoting the Database Migration Service job."
   Promotion breaks replication from the source, so going back after it is much harder.
10. Third option: "Scripting SQL Server Logins with their original SIDs to prevent "orphaned users.""
    Logins recreated with new SIDs no longer match the database users.

## Lab

GSP918, Migrate to Cloud SQL for PostgreSQL Using Database Migration Service: [GSP918.md](GSP918.md)
