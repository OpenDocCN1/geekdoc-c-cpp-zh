# # Transaction Scope

Transaction scope is a thread of execution—session. You establish a session when you connect to the Oracle Database 12c database. The session lets you set environment variables, such as SERVEROUTPUT, which lets you print from your PL/SQL programs. What you do during your session is visible only to you until you commit any changes to the database. After committing the changes, other sessions can see the changes you’ve made.

During a session, you can run one or more PL/SQL programs. They execute serially, or in sequence. The first program can alter the data or environment before the second runs, the second program can alter the data or environment before the third runs, and so on. This is true because your session is the main transaction. All activities depend on potentially all the prior activities. You can commit work, which makes all changes permanent, or reject work, which repudiates all or some changes.

PL/SQL program units provide ACID-compliant transactions across more than a single table. As discussed in the “Multiversion Concurrency Control” section of Appendix A, all INSERT, UPDATE, MERGE, and DELETE statements are ACID-compliant. ACID-compliant means an activity is atomic, consistent, isolated, and durable. Oracle’s MVCC design guarantees this behavior, and you can read more about it in Appendix A.

The power to control the session rests with the following three commands, which are Transaction Control Language (TCL) commands:

+   - The COMMIT statement commits all DML changes made from the beginning of the session or since the last ROLLBACK statement.
+   - The SAVEPOINT statement divides two epochs. An epoch is defined by the transactions between two relative points of time. A SAVEPOINT delimits two epochs.
+   - The ROLLBACK statement undoes all changes from now to an epoch or named SAVEPOINT, or now to the beginning of a SQL*Plus session.

These commands enable you to control what happens in your session and program routines. The beginning of a session is both the beginning of an epoch and an implicit SAVEPOINT statement. Likewise, the ending of a session is the ending of an epoch and an implicit COMMIT statement.

How you manage transaction scope differs between a single transaction scope and multiple transaction scopes. You create multiple transaction scopes when a function or procedure is designated as an autonomous stored program unit.

# ## Single Transaction Scope

A common business problem involves guaranteeing the sequential behavior of two or more DML statements. The idea is that either they all must succeed or they all must fail, and partial success is not an option. TCL commands let you guarantee the behavior of sequential activities in a single transaction scope.

The following program uses TCL commands to guarantee that both INSERT statements succeed or fail:

```
SQL> BEGIN
  2   -- Set savepoint.
  3
  4   SAVEPOINT all_or_nothing;
```