
Chapter 5, “Control Structures,” describes the conditional statements, iterative statements, cursor structures, and bulk statements. This chapter takes a complete look at IF statements and loops. Oracle implements the IF statement or CASE statement to manage conditional logic, and simple, FOR, and WHILE loops to manage iterative statements. The discussion of loops qualifies guard and sentinel values, and safeguards for dynamic sentinel values. This chapter covers how you manage cursors in loops and how you manage bulk processing DML statements.

Chapter 6, “Collections,” shows how you can work with SQL varray and table collections, as well as PL/SQL associative arrays (previously known as PL/SQL tables or index-by tables). This chapter’s discussion of varray and table collections explains how you can work with both Attribute Data Types (ADTs) and user-defined types (UDT). It also describes the differences between how to use and work with ADT and UDT variables. This chapter also covers how to work with PL/SQL-only associative arrays that use scalar data types or composite data types, which may be record types or object types. This chapter also qualifies the functions and procedures of the Oracle Collection API, and provides examples of using these functions and procedures.

Chapter 7, “Error Management,” explains how you use exceptions in PL/SQL. This chapter covers exception and scope, exception management built-in functions, user-defined exceptions, and exception stack functions. This chapter shows you how to find and solve the typical errors that can occur when writing PL/SQL programs. This chapter also shows you how to write exception handlers that manage unexpected runtime exceptions. You also learn how to manage exception stacks.

## Part II: PL/SQL Programming

Chapter 8, “Functions and Procedures,” explains the architecture of PL/SQL functions and procedures, transaction scope, function options and implementations, and procedure implementations. The architecture section covers how pass-by-value and pass-by-reference functions and procedures work, including how to write list stand-alone functions and procedures in the Oracle Database 12c. This chapter also covers SQL positional, named, mixed, and exclusionary call notation. It also describes the various ways you can define functions, like deterministic, parallel-enabled, pipelined, and result cache functions. It shows you how to object table functions that return collections of user-defined types. This chapter also covers how you write recursive and autonomous functions.

Chapter 9, “Packages,” explores how you can work with and use packages. This chapter covers package architecture, specifications, and bodies. It also covers definer rights and invoker rights mechanics, and describes how the database catalog manages the status and validity of package specifications and bodies. This chapter reviews the concepts how to write forward-referencing stubs and how to overload functions and procedures. It also shows you how to white list package specifications.

Chapter 10, “Large Objects,” shows you how to work with the BLOB, CLOB, and NCLOB internally managed data types and the BFILE externally managed data type. This chapter shows you how to create and work with character and binary large object that are internally managed, and how to work with externally managed binary files.

- Chapter 11, “Object Types,” covers how you work with object types. This chapter shows you how to declare, implement, and white list object types, as well as how to implement getters, setters, and object comparison functions. After covering those basics, this chapter covers inheritance and polymorphism before implementing object type collections.

- Chapter 12, “Triggers,” provides an introduction to database triggers and then shows you how to understand and implement various types of triggers, including DDL, DML, compound, instead-of, and system and database event triggers. It also introduces trigger restrictions.

- Chapter 13, “Dynamic SQL” explains the basics of dynamic SQL statements. This chapter covers Native Dynamic SQL (NDS) and the dbms_sql package. All four methods of dynamic SQL statements are covered, such as static DDL and DML statements, dynamic DML statements, dynamic SELECT statements with static SELECT-lists, and dynamic SELECT statements with dynamic SELECT-lists.

## Part III: Appendixes and Glossary

- Appendix A, “Oracle Database Primer,” explains the Oracle Database 12c architecture, how to start and stop the Oracle Database 12c server and the Oracle listener, Multiversion Concurrency Control, define rights and invoker rights, SQL interactive and batch processing, database administration, SQL tuning, and SQL tracing.

- Appendix B, “SQL Primer,” describes how to use SQL in Oracle Database 12c. This appendix covers SQL data types, DDL statements, DML statements, TCL statements, SELECT statements, and collection SET statements. This appendix also shows you how to unnest queries and how to work with persistent object types.

- Appendix C, “SQL Built-in Functions,” provides code complete samples that show you how to use key SQL built-in functions of Oracle Database 12c. This appendix covers character functions, data type conversion functions, datetime functions, collection management functions, collection SET operators, number functions, error handling functions, and miscellaneous functions.

- Appendix D, “PL/SQL Built-in Packages and Types,” explains how to use SQL the Oracle Database 12c. This appendix provides an introduction to new PL/SQL built-in packages and provides some examples of key packages.

- Appendix E, “Regular Expression Primer,” describes how to use regular expressions in SQL and PL/SQL.

- Appendix F, “Wrapping PL/SQL Code Primer,” shows you how to use the create_wrapped or wrap procedures of the dbms_ddl package.

- Appendix G, “PL/SQL Hierarchical Profiler Primer,” describes how to use the PL/SQL Hierarchical Profiler. This chapter shows you how to configure the schema, collect profile data, understand profiler output, and use the plshprof command-line utility.

- Appendix H, “PL/SQL Reserved Words and Keywords,” identifies which reserved words and keywords exist in Oracle Database 12c.

- Appendix I, “Mastery Check Answers,” provides the answers to all the “Mastery Check” sections of the chapters.

- The Glossary provides definitions of the key concepts identified in the book.

## Lexicon

There are many ways to write programs, and they generally differ between programming languages. SQL and PL/SQL code share that commonality: they are different languages and require different approaches. The three subsections cover, respectively, SQL lexicon, PL/SQL stored programs, and other conventions in syntax.

### SQL Lexicon

My recommendation on SQL statements is that you align your keywords on the left. That means placing SELECT list commas and WHERE clause logical AND [NOT] or OR [NOT] syntax on the left, because it allows you to sight read your code for errors. That recommendation is easy to follow, but my recommendations on how to write join syntax are more complex, because you may write joins that use ANSI SQL-89 or ANSI SQL-92. Whereas ANSI SQL-89 helps you organize tables as comma-delimited lists, ANSI SQL-92 has you specify the type of join using keywords. These are my suggestions on join syntax:

- Always use table aliases, because they ensure you won't run into an ambiguous column error when the SELECT list can return two or more columns with the same name. This can happen when you join tables that share the same column name. It's also a good practice to use aliases when you write a query from a single table, because you may subsequently add another table through a join. Appendix B covers the SELECT statement and syntax that supports this recommendation.

- When using ANSI SQL-89 and comma-delimited tables, place each table on its own line and the separating columns on the left, like SELECT list columns. This lets you sight read your programs. This doesn't apply to multiple-table UPDATE and DELETE statements found in Appendix B, and you should refer to those chapters for examples.

- When using ANSI SQL-92, you put the join conditions inside the FROM clause by using either the ON subclause or the USING subclause. Two common approaches seem to work best for most developers inside the FROM clause with the ON or USING subclause. In small (two or at maximum three) table joins, place the ON or USING subclause after the join on the same line. In large joins (three or more), place the ON or USING subclause on the line below the joining statement. When joins involve multiple columns, left-align logical AND [NOT] or OR [NOT] syntax to allow you to sight read your code. This is the same recommendation as I made for the WHERE clause at the beginning of the section, and it really works well generally.

- ANSI SQL-92 lets you use fully descriptive keywords or use only required keywords. While most of us would like to type the least amount of words possible, ultimately, our code goes to support staff, and its clarity can help avoid frivolous bug reports. Therefore, consider using INNER JOIN instead of JOIN, LEFT OUTER JOIN or RIGHT OUTER JOIN instead of LEFT JOIN and RIGHT JOIN, and FULL OUTER JOIN instead of FULL JOIN. I've shortened syntax in the book solely because the page-width constraints put a 70-character limit on code lines (or require shrinking the font, which make it less readable).

Now that I've written that, let me share my experience that not following syntax advice. The advice was given to me by my instructor at IBM's Santa Teresa Lab (now IBM's Silicon Valley Lab) when he taught me how to write SQL (actually SQL/DS [Structured Query Language/Data System])
