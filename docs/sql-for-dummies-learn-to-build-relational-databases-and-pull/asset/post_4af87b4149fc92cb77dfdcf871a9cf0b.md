
management system (DBMS) decides the best way to get you what you request.

All right, I just told you that SQL is not a procedural language — and that’s essentially true. However, millions of programmers out there (and you’re probably one of them) are accustomed to solving problems in a procedural manner. So, in recent years, there has been a lot of pressure to add some procedural functionality to SQL — and SQL now incorporates features of a procedural language — BEGIN blocks, IF statements, functions, and (yes) procedures. With these facilities added, you can store programs at the server, where multiple clients can use your programs repeatedly.

To illustrate what I mean by “tell the system what you want,” suppose you have an EMPLOYEE table from which you want to retrieve the rows that correspond to all your senior people. You want to define a senior person as anyone older than age 40 or anyone earning more than $100,000 per year. You can make the desired retrieval by using the following query:

```
SELECT * FROM EMPLOYEE WHERE Age > 40 OR Salary > 100000 ;
```

This statement retrieves all rows from the EMPLOYEE table where either the value in the Age column is greater than 40 or the value in the Salary column is greater than 100,000. In SQL, you don’t have to specify how the information itself is retrieved. The database engine examines the database and decides for itself how to fulfill your request. You need only specify what data you want to retrieve.

![](img/53aa434bb0522d8a751315156b105fa3_37_0.png)

A query is a question you ask the database. If any of the data in the database satisfies the conditions of your query, SQL retrieves that data.

Current SQL implementations lack many of the basic programming constructs that are fundamental to most other languages. Real-world applications usually require at least some of these programming constructs, which is why SQL is actually a data sublanguage. Even with the extensions that were added in 1999, 2003, 2005, and 2008, you still have to use SQL in combination with a procedural language (such as C++) to create a complete application.

You can extract information from a database in one of two ways:

- **Make an ad hoc query from your keyboard by just typing an SQL statement and reading the results from the screen.** Queries from the keyboard are appropriate when you want a quick answer to a specific question. To meet an immediate need, you may require information that you never needed before from a database. You’re likely never to need that information again, either, but you need it now. Enter the appropriate SQL query statement from the keyboard, and in due time, the result appears on your screen.

- Execute a program that collects information from the database and then reports on the information either onscreen or in a printed report. Incorporating an SQL query directly into a program is a good way to run a complex query that you're likely to run again in the future. That way, you can formulate a query just once for use as often as you want. Chapter 16 explains how to incorporate SQL code into programs written in another programming language.

## A (Very) Little History

SQL originated in one of IBM's research laboratories, as did relational database theory. In the early 1970s, as IBM researchers developed early relational DBMSs (or RDBMSs) systems, they created a data sublanguage to operate on these systems. They named the pre-release version of this sublanguage SEQUEL (Structured English QUERY Language). However, when it came time to formally release their query language as a product, they found that another company had already trademarked the product name “Sequel.” Therefore, the marketing gurus at IBM decided to give the release as a product a name that was different from SEQUEL but still recognizable as a member of the same family. So they named it SQL (pronounced ess-cue-el).

The syntax of SQL is a form of structured English, which is where its original name came from. However, SQL is not a structured language in the sense that computer scientists understand that term. Thus, despite the assumptions of many people, SQL is not an acronym standing for “structured query language.” It is a sequence of three letters that don’t stand for anything, just like the name of the C language does not stand for anything.

IBM's work with relational databases and SQL was well known in the industry even before IBM introduced its SQL/DS relational database (RDBMS) product in 1981. By that time, Relational Software, Inc. (now Oracle Corporation) had already released its first RDBMS. These early products immediately set the standard for a new class of database management systems. They incorporated SQL, which became the de facto standard for data sublanguages. Vendors of other relational database management systems came out with their own versions of SQL. Typically these other implementations contained all the core functionality of the IBM products, extended in ways that took advantage of the particular strengths of their own RDBMS product. As a result, although nearly all vendors used some form of SQL, compatibility between platforms was poor.

An implementation is a particular RDBMS running on a specific hardware platform.

Soon a movement began to create a universally recognized SQL standard to which everyone could adhere. In 1986, ANSI (the American National Standards Institute) released a formal standard named SQL-86. ANSI updated that standard in 1989 to SQL-89 and again in 1992 to SQL-92. As DBMS vendors proceed through new releases of their products, they try to bring their implementations ever closer to this standard. This effort has brought the goal of true SQL portability much closer to reality.

![](img/53aa434bb0522d8a751315156b105fa3_39_0.png)

The most recent full version of the SQL standard is SQL:2011 (ISO/IEC 9075-X:2011). In this book, I describe SQL as SQL:2011 defines the language. Every specific SQL implementation differs from the standard to a certain extent. Because the complete SQL standard is comprehensive, currently available implementations are unlikely to support it fully. However, DBMS vendors are working to support a core subset of the standard SQL language. The full ISO/IEC standard is available for purchase at http://webstore.ansi.org/, but you probably don't want to buy it unless you intend to create your own ISO/IEC SQL standard database management system. The standard is highly technical and virtually incomprehensible to anyone other than a computer language scholar.

## SQL Statements

The SQL command language consists of a limited number of statements that perform three functions of data handling: Some of them define data, some manipulate data, and others control data. I cover the data-definition statements and data-manipulation statements in Chapters 4 through 12; I detail the data-control statements in Chapters 13 and 14.

To comply with SQL:2011, an implementation must include a basic set of core features. It may also include extensions to the core set (which the SQL:2011 specification also describes). Table 2-1 lists the core plus the extended SQL:2011 statements. It’s quite a list. If you’re among those programmers who love to try out new capabilities, rejoice.

| ADD | DEALLOCATE | FREE LOCATOR |
| --- | --- | --- |
| | PREPARE | |
| ALLOCATE CURSOR | DECLARE | GET DESCRIPTOR |
| ALLOCATE DESCRIPTOR | DECLARE LOCAL TEMPORARY TABLE | GET DIAGNOSTICS |
| ALTER DOMAIN | DELETE | GRANT PRIVILEGE |
| ALTER ROUTINE | DESCRIBE INPUT | GRANT ROLE |
| ALTER SEQUENCE GENERATOR | DESCRIBE OUTPUT | HOLD LOCATOR |
| ALTER TABLE | DISCONNECT | INSERT |
| ALTER TRANSFORM | DROP | MERGE |
| ALTER TYPE | DROP ASSERTION | OPEN |
| CALL | DROP ATTRIBUTE | PREPARE |
| CLOSE | DROP CAST | RELEASE SAVEPOINT |
| COMMIT | DROP CHARACTER SET | RETURN |
| CONNECT | DROP COLLATION | REVOKE |
| CREATE | DROP COLUMN | ROLLBACK |
| CREATE ASSERTION | DROP CONSTRAINT | SAVEPOINT |
| CREATE CAST | DROP DEFAULT | SELECT |
| CREATE CHARACTER SET | DROP DOMAIN | SET CATALOG |
| CREATE COLLATION | DROP METHOD | SET CONNECTION |
| CREATE DOMAIN | DROP ORDERING | SET CONSTRAINTS |
| CREATE FUNCTION | DROP ROLE | SET DESCRIPTOR |
| CREATE METHOD | DROP ROUTINE | SET NAMES |
| CREATE ORDERING | DROP SCHEMA | SET PATH |
| CREATE PROCEDURE | DROP SEQUENCE | SET ROLE |
| CREATE ROLE | DROP SEQUENCE | SET SCHEMA |
| CREATE SCHEMA | DROP TABLE | SET SESSION AUTHORIZATION |
| CREATE SEQUENCE | DROP TRANSFORM | SET SESSION CHARACTERISTICS |
| CREATE TABLE | DROP TRANSLATION | SET SESSION COLLATION |
| CREATE TRANSFORM | DROP TRIGGER | SET TIME ZONE |
| CREATE TRIGGER | DROP TYPE | SET TRANSACTION |
| CREATE TYPE | EXECUTE IMMEDIATE | START TRANSACTION |
| CREATE VIEW | FETCH | UPDATE |
| DEALLOCATE DESCRIPTOR | | |
