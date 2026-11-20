# Answers

This section contains the answers to the lesson review questions and solutions to the case scenarios in this chapter.

# Lesson 1

+   1. Correct Answer: D
+   A. Incorrect: Backup operators can back up and restore files. Membership in this group will not resolve the described problem.
+   B. Incorrect: Cryptographic operators can perform special cryptographic operations. Membership in this group will not resolve the described problem.
+   C. Incorrect: Members of this group can run Performance Monitor. Membership in this group will not resolve the described problem.
+   D. Correct: You must add the agent account to the Pre-Windows 2000 Compatible Access group to ensure that jobs run by users who are not members of the local administrators group run correctly.

+   2. Correct Answer: A
+   A. Correct: This role gives Rooslan the appropriate permissions without providing permissions on the jobs of other users.
+   B. Incorrect: This role enables the holder to view information about other users' jobs.
+   C. Incorrect: This role enables the holder to run other users' job.
+   D. Incorrect: This role enables the holder to perform any SQL Server Agent job-related tasks.

+   3. Correct Answer: A
+   A. Correct: An alert based on a performance condition can ensure that a job is triggered.
+   B. Incorrect: An operator is a point of contact.
+   C. Incorrect: A maintenance plan is a set of predefined maintenance tasks. You can schedule maintenance plans, but they are not directly triggered by performance conditions.
+   D. Incorrect: A proxy is a set of credentials used to run a SQL Server Agent job.

+   4. Correct Answer: C
+   A. Incorrect: An operator is a point of contact.
+   B. Incorrect: An alert can trigger a job but cannot perform independent actions beyond triggering a job, notifying an operator, or writing an event to a log.