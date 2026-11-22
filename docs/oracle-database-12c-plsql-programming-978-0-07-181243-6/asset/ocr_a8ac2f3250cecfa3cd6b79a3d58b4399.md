You now have a high-level view of the PL/SQL language. Chapter 3 provides an overview of PL/SQL block structures and programming basics.

# # The Oracle Processing Architecture

Figure 1-2 shows the Oracle processing architecture, or how you “operate the car.” Notice that all input goes through the SQL*Plus environment and all results or notifications return through the same environment. That means you’re interacting with the SQL*Plus CLI when you’re working in the SQL Developer GUI, or through an external programming language such as PHP or Java. The only difference between external programming languages and PL/SQL is that you lose access to the interactive features of SQL*Plus when working through external calls in PHP or Java. You access the call mode of SQL*Plus when you call it through the Open Database Connectivity (ODBC) interface or JDBC interface.

As you can see in Figure 1-2, PL/SQL serves as the interface between the database and internally deployed Java libraries, file I/O (input/output) operations, and external procedures. SQL is the only point of access to the physical data, and as such it serves as an “automatic transmission” to the many processes that keep the Oracle Database 12c database running smoothly.

As covered in Appendix B, the SQL statement engine processes all types of SQL statements, which includes the following:

+   - **Data Definition Language (DDL) statements** `CREATE`, `ALTER`, `DROP`, `RENAME`, `TRUNCATE`, and `COMMENT`: They allow you to create, alter, drop, rename, truncate, and comment tables and other objects.
+   - **Data Manipulation Language (DML) statements** `SELECT`, `INSERT`, `UPDATE`, `DELETE`, and `MERGE`. They let you query, insert, change, and merge data in the database and remove data from the database.
+   - **Data Control Language (DCL) statements** `GRANT` and `REVOKE`. They let you grant and revoke privileges and groups of privileges (known as roles).
+   - **Transaction Control Language (TCL) statements** `COMMIT`, `ROLLBACK`, and `SAVEPOINT`. They let you control when to make data permanent or undo temporary changes. They enable you to control all-or-nothing behavior that’s `ACID` compliant (check Appendix A for the details).

A SQL statement can call a named PL/SQL program unit, and a PL/SQL block can call a SQL statement. A named PL/SQL program unit is a function or procedure stored in the database catalog. A PL/SQL call to a SQL statement can only include SQL data types and named PL/SQL program units stored in the database catalog. That means it can’t call a locally defined function inside a SQL statement. Procedures can’t be called inside a SQL statement directly; they must be contained inside a stored function. The reason that you can’t call a local function inside a SQL statement is that the SQL engine doesn’t have access to a local function.

A complete book would be required to cover all the features in the Oracle SQL implementation, but Appendix B certainly exposes the majority of core features that any reader will use to develop applications or administer a database. SQL is like the automatic transmission to all the complex engine parts that run the Oracle database. Beyond an introduction to SQL, Appendix C covers SQL built-in functions and Appendix D covers PL/SQL built-in packages.