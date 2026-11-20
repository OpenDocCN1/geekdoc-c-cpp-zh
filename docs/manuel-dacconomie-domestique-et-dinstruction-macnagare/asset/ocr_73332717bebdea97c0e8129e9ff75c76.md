C. Correct: You can configure a job to perform a set of separate executable tasks according to a schedule.
D. Incorrect: A proxy is a set of credentials used to run a SQL Server Agent job.

# Lesson 2

+   1. Correct Answer: D
+   A. Incorrect: A full backup will capture the necessary data but will also affect the existing restore sequence.
+   B. Incorrect: A transaction log backup will not capture all the necessary data, only the transaction log data since the last transaction log backup.
+   C. Incorrect: A differential backup will capture only data that changed since the last backup.
+   D. Correct: A copy backup will capture all the necessary data without affecting the existing restore sequence.

+   2. Correct Answer: C
+   A. Incorrect: A full backup captures all data when you want to capture only data that changed since the last full backup.
+   B. Incorrect: Transaction log backups capture only transaction log data that changed since the last transaction log backup.
+   C. Correct: A differential backup captures all data that has changed since the last full backup.
+   D. Incorrect: A copy backup can be either a transaction log or a full backup. It captures either a full copy of the database or a transaction log without affecting the existing backup sequence.

+   3. Correct Answer: C
+   A. Incorrect: The master database is not regenerated each time you restart the Database Engine. You should back up the master database regularly.
+   B. Incorrect: The msdb database is not regenerated each time you restart the Database Engine. You should back up the msdb database regularly.
+   C. Correct: The tempdb database is re-created each time you restart the Database Engine.
+   D. Incorrect: The model database is not regenerated each time you restart the Database Engine. You should back up this database whenever you make changes to it.

+   4. Correct Answer: A
+   A. Correct: Backups are taken on secondary replicas but can be taken on the primary if the primary is the only available replica.
+   B. Incorrect: Backups are taken on the secondary replica only.