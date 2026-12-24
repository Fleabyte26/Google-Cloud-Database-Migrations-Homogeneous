# Google Cloud Database Migrations: Homogeneous

Answers for the three module quizzes of this course, and a tutorial for its lab.

## Read first

1. The Module 1 Quiz has a faulty answer key (checked Dec 23, 2026). The correct answers score 30%. To pass, use the list "Answers the quiz accepts" below.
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

Coming.

## Module 3 Quiz

Coming.

## Lab

Coming.
