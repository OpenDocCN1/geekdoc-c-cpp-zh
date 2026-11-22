# Transaction Scope

As discussed in the “Data Transactions” section of Appendix A, transaction scope is a thread of execution—a process. You establish a session when you connect to the database. What you do during your session is visible only to you until you commit any changes to the database. After committing the changes, other sessions can see the changes you’ve made.

During a session, you can run one or more PL/SQL programs. They execute serially, or in sequence. The first program can alter the data or environment before the second runs, and so on. This is true because your session is the main transaction. All activities depend on one or more prior activities. You can commit work, making all changes permanent, or reject work, repudiating all or some changes.

Functions and procedures are the natural way to guarantee ACID compliance when you want to guarantee the ACID compliance across two or more DML statements. Appendix A explains ACID compliance. Oracle Database 12c database implements all INSERT, UPDATE, DELETE, and MERGE statements as ACID-compliant transactions. However, sometimes you may want to perform two DML statements against the same or different tables, and the only way to guarantee that such behavior is ACID compliant is to use a function or procedure. You enclose the collection of DML statements in a single transaction scope within the stored program unit, as illustrated in Figure 8-4.

![](bbox=[0.15, 0.45, 0.85, 0.88])

FIGURE 8-4. Stored program transaction flow