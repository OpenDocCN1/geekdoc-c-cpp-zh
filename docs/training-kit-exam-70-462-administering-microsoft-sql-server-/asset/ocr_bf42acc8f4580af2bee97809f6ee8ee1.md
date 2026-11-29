# Answers

This section contains the answers to the lesson review questions and solutions to the case scenarios in this chapter.

# Lesson 1

+   1. Correct Answer: B
+      A. Incorrect: You should not use the WITH RECOVERY option. You must use the WITH NORECOVERY option when restoring a backed-up database when preparing a mirror instance.
+      B. Correct: You must restore the database by using the WITH NORECOVERY option when preparing a mirror instance.
+      C. Incorrect: You should not use the WITH STANDBY option. You must use the WITH NORECOVERY option when restoring a backed-up database when preparing a mirror instance.
+      D. Incorrect: You should not use the WITH KEEP_REPLICATION option. You must use the WITH NORECOVERY option when restoring a backed-up database when preparing a mirror instance.

+   2. Correct Answer: D
+      A. Incorrect: You must use certificate authentication when the SQL Server Agent accounts are not members of an Active Directory domain.
+      B. Incorrect: Both domain-based and local accounts can be used for the SQL Server Agent service account, so using a Server Core host operating system is not enough to require certificate authentication.
+      C. Incorrect: Managed Service Accounts are domain accounts. You must use certificate authentication when the SQL Server Agent accounts are not members of an Active Directory domain.
+      D. Correct: Virtual accounts are local accounts that can be used with service accounts. You must use certificate authentication when the SQL Server Agent accounts are not members of an Active Directory domain.

+   3. Correct Answer: C
+      A. Incorrect: SQL Server Web edition can function as a witness instance, but this edition does not support high-performance mode.
+      B. Incorrect: SQL Server Standard edition supports high-safety and witness modes. This edition does not support high-performance mode.
+      C. Correct: SQL Server Enterprise edition supports high-safety, high-performance, and witness modes.