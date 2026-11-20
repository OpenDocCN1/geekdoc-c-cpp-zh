+   28.1 Introduction
+   28.2 Relational Databases
+   28.3 Relational Database Overview: The books Database
+   28.4 SQL
+   28.4.1 Basic SELECT Query
+   28.4.2 WHERE Clause
+   28.4.3 ORDER BY Clause
+   28.4.4 Merging Data from Multiple Tables: INNER JOIN
+   28.4.5 INSERT Statement
+   28.4.6 UPDATE Statement
+   28.4.7 DELETE Statement
+   28.5 Instructions for Installing MySQL and MySQL Connector/J
+   28.6 Instructions for Setting Up a MySQL User Account
+   28.7 Creating Database books in MySQL
+   28.8 Manipulating Databases with JDBC
+   28.8.1 Connecting to and Querying a Database
+   28.8.2 Querying the books Database
+   28.9 RowSet Interface
+   28.10 Java DB/Apache Derby
+   28.11 PreparedStatements
+   28.12 Stored Procedures
+   28.13 Transaction Processing
+   28.14 Wrap-Up
+   28.15 Web Resources
+   Summary | Self-Review Exercise | Answers to Self-Review Exercise | Exercises

# 28.1 Introduction

A database is an organized collection of data. There are many different strategies for organizing data to facilitate easy access and manipulation. A database management system (DBMS) provides mechanisms for storing, organizing, retrieving and modifying data for many users. Database management systems allow for the access and storage of data without concern for the internal representation of data.

Today’s most popular database systems are relational databases (Section 28.2). A language called SQL—pronounced “sequel,” or as its individual letters—is the international standard language used almost universally with relational databases to perform queries (i.e., to request information that satisfies given criteria) and to manipulate data. [Note: As you learn about SQL, you’ll see some authors writing “a SQL statement” (which assumes the pronunciation “sequel”) and others writing “an SQL statement” (which assumes that the individual letters are pronounced). In this book we pronounce SQL as “sequel.”]

Some popular relational database management systems (RDBMSs) are Microsoft SQL Server, Oracle, Sybase, IBM DB2, Informix, PostgreSQL and MySQL. The JDK now comes with a pure-Java database called Java DB—Oracle’s version of Apache Derby. In this chapter, we present examples using MySQL and Java DB.

Java programs communicate with databases and manipulate their data using the Java Database Connectivity (JDBC™) API. A JDBC driver enables Java applications to connect to a database in a particular DBMS and allows you to manipulate that database using the JDBC API.

> **Software Engineering Observation 28.1**
> Using the JDBC API enables developers to change the underlying DBMS (for example, from Java DB to MySQL) without modifying the Java code that accesses the database.

1. Before using this chapter, please review the Before You Begin section of the book.