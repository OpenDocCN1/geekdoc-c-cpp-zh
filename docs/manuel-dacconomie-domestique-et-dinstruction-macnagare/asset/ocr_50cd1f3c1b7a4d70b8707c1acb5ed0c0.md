# QUESTION 17  Correct Answer: C

+   A. Incorrect. This line creates a new file table named DocStore.
+   B. Incorrect. This line configures the database as partially contained.
+   C. Correct. This line designates the folder that hosts the FILESTREAM file.
+   D. Incorrect. This line configures the directory used for file tables, not for FILESTREAM.

# QUESTION 18  Correct Answer: A

+   A. Correct. You use the ALTER DATABASE statement with the MODIFY FILEGROUP parameter to make a filegroup read-only.
+   B. Incorrect. The ALTER ENDPOINT statement enables you to modify the properties of an endpoint. You cannot use this statement to make a filegroup read-only.
+   C. Incorrect. The ALTER SCHEMA statement enables you to modify the properties of a schema. You cannot use this statement to make a filegroup read-only.
+   D. Incorrect. The ALTER TABLE statement enables you to modify the properties of a table. You cannot use this statement to make a filegroup read-only.

# QUESTION 19  Correct Answer: B

+   A. Incorrect. This statement is used when you attach an encrypted database to a new instance but cannot be used to change the master key password.
+   B. Correct. Use the ALTER MASTER KEY statement to change the password of the database master key.
+   C. Incorrect. This statement enables you to remove the database master key but cannot be used to change the master key password.
+   D. Incorrect. This statement enables you to close the master key in a session but cannot be used to change the master key password.

# QUESTION 20  Correct Answer: D

+   A. Incorrect. Line 24 enables database authentication; it does not create a database master key.
+   B. Incorrect. Line 09 enables FILESTREAM at the instance level; it does not create a database master key.
+   C. Incorrect. Line 30 configures the Litware2012 database to use partial containment; it does not create a database master key.
+   D. Correct. You can create certificates only after you have created the database master key.