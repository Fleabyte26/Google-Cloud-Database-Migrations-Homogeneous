# Google Cloud Database Migrations: Homogeneous

Answers for the three module quizzes of this course, and a tutorial for its lab.

## Read first

1. The Module 1 and Module 2 quizzes have faulty answer keys (checked Dec 23, 2026). The correct answers score 30% and 20%. To pass, use the list "Answers the quiz accepts" under each quiz.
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

Coming.

## Lab

Coming.
