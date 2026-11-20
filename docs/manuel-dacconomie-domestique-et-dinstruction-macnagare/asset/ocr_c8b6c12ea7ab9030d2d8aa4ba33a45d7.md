D. Incorrect: You cannot use the bcp utility to save an export or import configuration as an Integration Services package for later use.

# 3. Correct Answers: B and C

A. Incorrect: Although the bcp utility can export the contents of an entire table and then insert that data into another table, the destination table must already exist.

B. Correct: You can use the SELECT...INTO Transact-SQL statement to copy the contents of one table to another table in a separate database on the same instance while having the destination table automatically created during the process.

C. Correct: You can use the Import and Export Wizard to copy the contents of one table to another table in a separate database on the same instance while having the destination table automatically created during the process.

D. Incorrect: Although you can use the Copy Database Wizard to copy an entire database, you cannot use this wizard to copy a single table.

# 4. Correct Answers: A and D

A. Correct: You can use the Import and Export Wizard to connect to a remote OLE DB data source when you need to import a substantial amount of data.

B. Incorrect: Although you can use the Copy Database Wizard to copy an entire SQL Server database, you do not use this tool to import data from an OLE DB data source.

C. Incorrect: You can use the bcp utility only to import and export data from a local SQL Server instance.

D. Correct: You can use the OPENROWSET(BULK) function as part of a statement that imports a substantial amount of data from a remote OLE DB data source.

# 5. Correct Answers: A and C

A. Correct: You can use the bcp utility to perform a bulk export of data from a table to a file.

B. Incorrect: You can use the BULK INSERT Transact-SQL statement only to import data from a file. You cannot use this statement to export data to a file.

C. Correct: You can use the Import and Export Wizard to export all the data hosted in a table to a file.

D. Incorrect: You can use the Copy Database Wizard to copy a database from one instance to another. You cannot use this wizard to export data from a table to a file.

# Case Scenario 1

1. You should copy the databases from the production hosts to the virtual machines in the development private cloud. You could use the backup and restore method of copying the databases or the Copy Database Wizard by using the object model to