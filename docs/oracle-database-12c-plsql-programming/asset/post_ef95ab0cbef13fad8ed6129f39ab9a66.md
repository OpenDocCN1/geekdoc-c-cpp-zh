
### Implications of Multiversion Read Consistency
- A Common Data Warehousing Technique That Fails
- An Explanation for Higher Than Expected I/O on Hot Tables

### Write Consistency
- Consistent Reads and Current Reads
- Seeing a Restart
- Why is a Restart Important to Us?

### Summary

## Chapter 8: Transactions

### Transaction Control Statements

### Atomicity
- Statement-Level Atomicity
- Procedure-Level Atomicity
- Transaction-Level Atomicity
- DDL and Atomicity

### Durability
- WRITE Extensions to COMMIT
- COMMITs in a Nondistributed PL/SQL Block

### Integrity Constraints and Transactions
- IMMEDIATE Constraints
- DEFERRABLE Constraints and Cascading Updates

### Bad Transaction Habits
- Committing in a Loop
- Using Autocommit

### Distributed Transactions

### Autonomous Transactions
- How Autonomous Transactions Work
- When to Use Autonomous Transactions

### Summary

## Chapter 9: Redo and Undo

- What Is Redo?
- What Is Undo?
- How Redo and Undo Work Together
- Example INSERT-UPDATE-DELETE-COMMIT Scenario
- Commit and Rollback Processing
- What Does a COMMIT Do?
- What Does a ROLLBACK Do?
- Investigating Redo
- Measuring Redo
- Can I Turn Off Redo Log Generation?
- Why Can't I Allocate a New Log?
- Block Cleanout
- Log Contention
- Temporary Tables and Redo/Undo
- Investigating Undo
- What Generates the Most and Least Undo?
- ORA-01555: Snapshot Too Old Error
- Summary

## Chapter 10: Database Tables

- Types of Tables
- Terminology
- Segment
- Segment Space Management
- High-water Mark
- FREELISTS
- PCTFREE and PCTUSED
- LOGGING and NOLOGGING
- INITRANS and MAXTRANS

### Heap Organized Tables

### Index Organized Tables
- Index Organized Tables Wrap-up

### Index Clustered Tables
- Index Clustered Tables Wrap-up

### Hash Clustered Tables
- Hash Clustered Tables Wrap-up

### Sorted Hash Clustered Tables

### Nested Tables
- Nested Table Syntax
- Nested Table Storage
- Nested Tables Wrap-up

### Temporary Tables
- Statistics Prior to 12c
- Statistics Starting with 12c
- Temporary Tables Wrap-up

### Object Tables
- Object Tables Wrap-up

### Summary

## Chapter 11: Indexes

- An Overview of Oracle Indexes

### B*Tree Indexes
- Index Key Compression
- Reverse Key Indexes
- Descending Indexes
- When Should You Use a B*Tree Index?
- B*Trees Wrap-up
