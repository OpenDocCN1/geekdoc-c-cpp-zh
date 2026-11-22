
![](img/c6a9fe25b56d6a929c5823c3d9577ddc_35_0.png)

## PART I

### Oracle PL/SQL

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_37_0.png)

## CHAPTER 1

### Oracle PL/SQL Development Overview

This chapter introduces you to Oracle PL/SQL development. Understanding the how, what, and why of a programming language provides a strong foundation for learning how to use the programming language effectively to solve problems.

This chapter covers the following:

- PL/SQL's history and background
- Oracle development architecture

The development examples in this book are presented using the SQL*Plus tool because it's the lowest common denominator when it comes to Oracle development. Although development tools such as Dell's Toad and Oracle Developer are great in many ways, they also have a few weaknesses. Their greatness lies in simplifying tasks and disclosing metadata that otherwise might be hidden for months or years. Their weaknesses are more subtle. Tools provide opportunities to solve problems without requiring that you understand either the problem or the solution. Occasionally, this may lead you to choose a suggested solution that is suboptimal or incorrect. Relying on tools also stymies the learning process for new developers. While SQL*Plus is also a tool, it's the foundational tool upon which all other integrated development environments (IDEs) are based. A solid understanding of Oracle basics and SQL*Plus lets you use IDE tools more effectively.

### PL/SQL's History and Background

This is the short version of how Oracle Corporation came to exist in its present form. In the 1970s, Larry Ellison recognized a business opportunity in the idea of relational database management systems (RDBMSs). Along with a few friends, Ellison formed the company Software Development Laboratories (SDL) in 1977. A few years later, the founders changed the company name to Relational Software, Inc. (RSI), and subsequently changed it first to Oracle Systems Corporation and finally to Oracle Corporation. Through a combination of its own internal development and the acquisition of multiple companies over the past three and a half decades, Oracle, as it is commonly called, has captured the majority of the RDBMS market.

The concept of an RDBMS is complex. More or less, the idea is to (a) store information about how data is stored or structured, (b) store the data, and (c) access and manage both the structure and data through a common language. Structured Query Language (SQL) is that language (pronounced “sequel” in this book).

Oracle innovated beyond the original specification of SQL and created its own SQL dialect, Procedural Language/Structured Query Language (PL/SQL). While many of the new features of PL/SQL were adopted by the ANSI 92 SQL standard, some remain proprietary to Oracle Database. Those proprietary features give Oracle a competitive edge. Unlike some companies, Oracle isn't content to simply be the leader. It maintains its lead and competitive edge because it continues to innovate. Likewise, Oracle currently sets the industry standard for relational and object-relational databases.

Oracle created PL/SQL in the late 1980s, recognizing the need for a procedural extension to SQL. PL/SQL was and remains an innovative imperative language that supports both event-driven and object-oriented programming. Perhaps the most important aspect of PL/SQL is that you can call SQL statements from inside it, and call PL/SQL from SQL. People still shy away from PL/SQL because they want to remain database agnostic, which is a fancy way to say they want SQL solutions that are easily portable to other platforms. Although major competitors have added stored procedures to their competing database products, they've failed to deliver the same power and capability of PL/SQL. The single exception is IBM, which simply implemented PL/SQL very similarly to how it works in Oracle Database. Unfortunately for IBM, the collections of Oracle SQL and PL/SQL built-ins and proprietary SQL extensions leave Oracle in the RDBMS technology lead. In the late 1990s, Oracle saw the need for an object-relational extension to SQL. In response, it introduced object types in the Oracle 8 database and transformed the Oracle database server. It went from a relational database management system (RDBMS) to an object-relational database management system (ORDBMS). Oracle continued to improve how object types work in Oracle 8i, 9i, 10g, and 12c releases. PL/SQL is a natural gateway to both creating and using these object types. Clearly, PL/SQL enabled the deployment and evolution of object-relational technologies in the Oracle database.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_39_0.png)

NOTE The term object-relational model is interchangeable with the term extended-relational model, but Oracle prefers the former term over the latter.

Oracle also recognized, in 1998, the importance of implementing a Java Virtual Machine (JVM) inside the database. Oracle introduced a JVM in Oracle 9i Database. Oracle made improvements in the implementation of the JVM in Oracle Database 10g, 11g, and 12c. PL/SQL interfaces are used to access internal Java libraries that run in the JVM and to access external libraries in C-callable languages. The full functionality of an ORDBMS is possible because of the powerful combination of PL/SQL and an embedded JVM. In fact, PL/SQL has made possible the object-relational model we know as the Oracle database.

Figure 1-1 shows a timeline that covers the evolution of PL/SQL in the Oracle database. Interestingly, Oracle has provided 12 major feature upgrades during the 28-year history of the language. You’ll note that Pascal is all but dead and gone, and Ada has had only four upgrades in the past 30+ years. The only language other than PL/SQL showing such feature investment is Java, which Oracle now owns.

From my years of experience with the product and other databases, I conclude that Oracle made the right call by adding PL/SQL to the Oracle database. PL/SQL is an extremely valuable and powerful tool for leveraging the database server. The ability to exploit the Oracle Database 12c server is critical to developing dynamic and effective database-centric applications.

### Review Section

This section has presented the following details about the history and background of Oracle database:

- Oracle evolved from Relational Software, Inc. (RSI), which evolved from Software Development Laboratories (SDL).
- The SQL language is the interface to the Oracle Database 12c database engine, and Oracle extensions provide a competitive advantage.
- The PL/SQL language extends the behavior of SQL and has enabled the evolution of object-relational technologies.
- PL/SQL wraps access to embedded Java libraries.
- PL/SQL makes possible the implementation of an object-relational Oracle database.
- PL/SQL enables developers to exploit the Oracle Database 12c server.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_40_0.png)

FIGURE 1-1. PL/SQL Language timeline

### Oracle Development Architecture

The architecture of a database has many levels. At the core of Oracle Database 12c is SQL. SQL is the interface to the Oracle Database 12c database engine, analogous to the steering wheel, brakes, and dashboard of a car. Analogous to the car engine is the server software, which includes an “engine” that stores and processes data, a “transmission” that governs transactions, and an enhanced “odometer” that logs what the system does to files. The server software also includes support programs that manage the system’s content integrity, which are analogous to tires, body components, seat cushions, and bumpers. You can find much more about the Oracle Database 12c architecture in Appendix A.

Good mechanics must be aware of all the components that make up the vehicle. Likewise, database administrators (DBAs) must be aware of the many components related to an Oracle database system. The DBA is the primary mechanic who works with the engine, with the database
