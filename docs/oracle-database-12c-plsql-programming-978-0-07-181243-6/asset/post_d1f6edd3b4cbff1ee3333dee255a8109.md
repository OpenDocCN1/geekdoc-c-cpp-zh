
autonomous transaction scope can succeed or fail independently of the main routine. However, the main routine can also fail when an exception is raised in an autonomous transaction. Multiple transaction scope programs are complex. You should be sure the benefits outweigh the risk when using multiple transaction scope solutions.

### Review Section

This section has described the following points about transaction scope:

- Oracle Database is always in transaction mode, which differs from other databases such as MySQL.
- Transaction scope ensures that either all or nothing happens when inserting, updating, or deleting data from two or more tables.
- You should always set a SAVEPOINT before attempting to insert, update, or delete data from two or more tables.
- You should always roll back transactions when one part of a multiple-part transaction fails to ensure ACID-compliant transaction (see Appendix A for a more complete description of ACID compliance).

### Database Triggers

Database triggers are specialized stored programs that are triggered by events in the database. They run between when you issue an INSERT, UPDATE, MERGE, or DELETE statement and commit the change from the SQL DML statement. They use an anonymous block structure, and they're stored inside columns that use the LONG data type. The mechanics of passing variables between the SQL DML statement and anonymous block are complex and left for full discussion in Chapter 12.

An SQL statement followed by a COMMIT statement is called a transaction process, or a two-phase commit (2PC) protocol. ACID-compliant transactions use a 2PC to manage one SQL statement or collections of SQL statements. In a 2PC model, the INSERT, UPDATE, MERGE, or DELETE DML statement starts the process and submits changes. These DML statements can also act as events that fire database triggers assigned to the table being changed.

As a result of triggers working between the first and second stage of a two-phase commit (2PC) protocol, you cannot use the following TCL statements in triggers: SAVEPOINT, ROLLBACK, or COMMIT. You can define four types of triggers in the Oracle Database 11g family of products:

- DDL triggers These triggers fire when you create, alter, rename, or drop objects in a database schema. They are useful to monitor poor programming practices, such as when programs create and drop temporary tables rather than use Oracle collections effectively in memory. Temporary tables can fragment disk space and, over time, degrade the database performance.

- **DML or row-level triggers** These triggers fire when you insert, update, or delete data from a table. You can use these types of triggers to audit, check, save, and replace values before they are changed. Automatic numbering of pseudo-numeric primary keys is frequently done by using a DML trigger.

- **INSTEAD OF triggers** These triggers enable you to stop performance of a DML statement and redirect the DML statement. INSTEAD OF triggers are often used to manage how you write to views that disable a direct write because they're not updatable views. The INSTEAD OF triggers apply business rules, and directly insert, update, or delete rows in appropriate tables related to these updatable views.

- **System or database event triggers** These triggers fire when a system activity occurs in the database, like the logon and logoff event triggers described in Chapter 12. These triggers enable you to track system events and map them to users.

All four trigger types are covered in depth in Chapter 12. No review section is necessary here because all four would simply repeat the preceding list.

### Summary

This chapter has reviewed the PL/SQL basics and explained how to jump-start your PL/SQL skills. The coverage should serve to whet your appetite for more exploration of PL/SQL.

### Mastery Check

The mastery check is a series of true-or-false and multiple-choice questions that let you confirm how well you understand the material in the chapter. You may check Appendix I for answers to these questions.

### True or False:

- 1. ___A basic block in PL/SQL must have at least a null statement to compile.
- 2. ___The `elsif` statement lets you branch execution in an `if` statement.
- 3. ___The `DECLARE` block is where you put all variable, cursor, and local function and procedure implementations.
- 4. ___An `EXCEPTION` block is where you put handling for errors raised in the declaration block of the same anonymous or named program unit.
- 5. ___The colon and equal sign (:=) is the only assignment operator in PL/SQL.
- 6. ___You need to provide forward-referencing stubs for local functions or procedures to avoid a procedure or function "not declared in this scope" error.
- 7. ___Oracle supports both simple and searched `case` statements.
- 8. ___Oracle supports SQL and PL/SQL collections as parameter and return value data types.
- 9. ___Packages let you define overloaded functions and procedures.
- 10. ___Database triggers run between the first phase of a DML statement and the `COMMIT` statement.

### Multiple Choice:

- 11. Which parameter modes are supported in Oracle PL/SQL? (Multiple answers possible)
  - A. IN
  - B. INOUT
  - C. OUT
  - D. IN OUT
  - E. All of the above

- 12. Which of the following are valid loop structures in PL/SQL? (Multiple answers possible)
  - A. A simple loop
  - B. A FOR loop
  - C. A WHILE loop
  - D. An UNTIL loop
  - E. All of the above

- 13. A simple case statement works with which of the following data types? (Multiple answers possible)
  - A. A TEXT data type
  - B. A VARCHAR2 data type
  - C. A NCHAR data type
  - D. A CHAR data type
  - E. A DATE data type

- 14. Which of the following isn't a keyword in PL/SQL?
  - A. RECORD
  - B. REVERSE
  - C. CURSOR
  - D. LIMIT
  - E. STRUCTURE

- 15. Which of the following isn't a cursor attribute?
  - A. %FOUND
  - B. %ISOPEN
  - C. %TYPE
  - D. %NOTFOUND
  - E. %ROWCOUNT

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_145_0.png)

## CHAPTER 4 Language Fundamentals

This chapter builds on the discussion of PL/SQL architecture in Chapter 1 and PL/SQL basics in Chapter 3. It explains scalar and composite variables and how you assign values to these variable types.

The chapter is divided into two sections:

- Lexical units
- Variable and data types

Lexical units are the bricks and mortar that let you build programs. The next two sections cover these fundamentals.

### Lexical Units

Lexical units are the building blocks in programming languages. They enable you to build PL/SQL programs. You develop lexical units by combining valid characters and symbols. Lexical units can be delimiters, identifiers, literals, or comments. Delimiters act like the mortar because they provide semantic elements like operators or string literal delimiters. Identifiers are bricks because they include reserved words and keywords as well as both subroutine and variable names. Literals are a convenient way for you to introduce string and numeric constants into your programs. Comments aren't bricks or mortar, but they're important because they help you (or some other future developer) see what you're doing.

### Delimiters

Lexical delimiters are symbols or symbol sets. They can act as delimiters or provide other functions in programming languages. Other functions provided by lexical delimiters are assignment, concatenation, comparison, math, and statement controls.

The most common example of a delimiter is the character string delimiter. In PL/SQL, you delimit string literals by using a set of single quotes (' '). Table 4-1 covers the full set of delimiters and provides some examples of how to use delimiters in the language. The examples include coding techniques and concepts explained in more detail later in this book.

| Symbol | Type | Description |
| :--- | :--- | :--- |
| := | Assignment | The assignment operator is a colon immediately followed by an equal sign. It is the only assignment operator in the language. You assign a right operand to a left operand, like a := b + c; This adds the numbers in variables b and c and then assigns the result to variable a. The addition occurs before the assignment due to operator precedence, which is covered later in this chapter. |
