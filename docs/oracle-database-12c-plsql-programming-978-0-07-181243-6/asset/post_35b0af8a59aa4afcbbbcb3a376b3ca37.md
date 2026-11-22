
| Entry | Page |
|-------|------|
| Supporting Scripts | 997 |
| Summary | 997 |
| **E Regular Expression Primer** | 999 |
| Regular Expression Introduction | 1000 |
| Character Classes | 1000 |
| Collation Classes | 1003 |
| Metacharacters | 1004 |
| Metasequences | 1006 |
| Literals | 1007 |
| Regular Expression Implementation | 1007 |
| REGEXP_COUNT Function | 1007 |
| REGEXP_INSTR Function | 1011 |
| REGEXP_LIKE Function | 1013 |
| REGEXP_REPLACE Function | 1014 |
| REGEXP_SUBSTR Function | 1015 |
| Supporting Scripts | 1017 |
| Summary | 1017 |
| **F Wrapping PL/SQL Code Primer** | 1019 |
| Limitations of Wrapping PL/SQL | 1020 |
| Limitations of the PL/SQL wrap Utility | 1021 |
| Limitations of the DBMS_DDL.WRAP Function | 1021 |
| Using the wrap Command-Line Utility | 1021 |
| Using the DBMS_DDL.Command-Line Utility | 1021 |
| WRAP Function | 1022 |
| CREATE_WRAPPED Procedure | 1026 |
| Summary | 1028 |
| **G PL/SQL Hierarchical Profiler Primer** | 1029 |
| Configuring the Schema | 1030 |
| Collecting Profiler Data | 1032 |
| Understanding Profiler Data | 1035 |
| Reading the Raw Output | 1035 |
| Defining the PL/SQL Profiler Tables | 1037 |
| Querying the Analyzed Data | 1039 |
| Using the plshprof Command-Line Utility | 1040 |
| Supporting Scripts | 1043 |
| Summary | 1043 |
| **H PL/SQL Reserved Words and Keywords** | 1045 |
| Summary | 1053 |
| **I Mastery Check Answers** | 1055 |
| Chapter 1 | 1056 |
| Chapter 2 | 1058 |
| Chapter 3 | 1060 |
| Chapter 4 | 1063 |
| Chapter 5 | 1065 |
| Chapter 6 | 1067 |
| Chapter 7 | 1069 |
| Chapter 8 | 1071 |
| Chapter 9 | 1074 |
| Chapter 10 | 1076 |
| Chapter 11 | 1078 |
| Chapter 12 | 1080 |
| Chapter 13 | 1082 |
| **Glossary** | 1085 |
| **Index** | 1101 |

## Acknowledgments

Many thanks go to Paul Carlstroem, Amanda Russell, Harry Popli, and the production team that made this book a possibility. There are many unsung heroes and heroines in the production department because they're behind the scenes. The production department typists, proofreaders, and give their all to make books real, and while I don't know all their names, they deserve acknowledgment for their meticulous work.

Special thanks go to Bill McManus, the copy editor. He gave an awesome effort to keep the book consistent, well written, and well organized! Special thanks for moral and project support to Paul Carlstroem and Amanda Russell because they were critical to my success, especially as the project went beyond a year. Thanks to Sheila Cepero, who manages the Oracle Publishers Program, for her help with the Oracle Database 12c beta testing cycle, and to Lynn Snyder, who managed the Oracle Database 12c program. Thanks to John Harper who contributed elements of Appendix A and wrote Appendix D. John also acted as a second technical editor for the rest of the book, and his great eye for detail certainly contributed to the quality of the book.

Thanks to Pablo Ribaudi for his contributions to Appendix A on data governance. As the Information Governance Manager, he led the LDS Church's Information Communication Services team that won the Data Governance Best Practice Award from Deloitte International LLC.

Thanks to the many students and lab tutors who took an interest in this project, like Craig Christensen, Jeremy Heiner, Matthew Mason, Alan Pynes, and Jordan Smith. Also, thanks to Kent Jackson for reading elements of the book and providing suggestions for improvements, and to Steve Rigby, my department chair, for his support in the project.

This page has been intentionally left blank

## Introduction

This book shows you how to use the PL/SQL programming language. It is full of examples and techniques that can help you build robust database-centric applications. Appendix A shows you the basics of what you should know as an Applications DBA or developer, like starting and stopping the Oracle database and listener, using SQL*Plus as the command-line interface, SQL Developer as the free cross-platform GUI interface, and techniques for SQL tuning. Appendices B, C, and D show you how to write SQL, use SQL built-in functions, and use PL/SQL built-in packages. The remaining appendixes show you how to use regular expression functions, obfuscate your PL/SQL code through wrapping it, use the hierarchical profiler for PL/SQL, and discover reserved and keywords.

As an author, the Introduction typically is either the last thing I write or the first thing you write. Unlike my strategy for the previous edition, this time I drafted the introduction before writing anything else, and that helped me to make sure I stayed true to a planned course. As indicated in my Acknowledgments page, the production staff also helps clear up what I write, and their talent is critical to bringing a quality book into print. The introduction covers the following:

- The “Book Outline” section summarizes each chapter in a sentence or two, and should be worth a quick look to give you an overview of how this book is structured.
- The “Lexicon” section gives you the rationale for variable naming conventions in the book and provides recommended time-saving techniques you can use when debugging your code.
- The “Data Model and Source Code to Download” section describes the basis for the examples and tells you where to find the code that creates and seeds the sample video store database.

## Book Outline

The book has three parts: “PL/SQL Fundamentals,” “PL/SQL Programming,” and “Appendixes and Glossary.” In the first two parts of the book, each major section of each chapter ends with a “Review Section” that lists the key points presented in that section. Also, each of the chapters in the first two parts concludes with a “Mastery Check,” containing ten true-or-false questions and five multiple-choice questions to help you ensure that you understand the material covered in the chapter. The answers are provided in Appendix I.

The third part, “Appendixes and Glossary,” contains primers on Oracle Database 12c, SQL, SQL built-in functions, PL/SQL built-in packages, regular expressions, wrapping PL/SQL code, the PL/SQL hierarchical profiler, and reserved word and keywords. As mentioned, Appendix I provides the answers to the “Mastery Check” sections. A glossary follows the last appendix.

## Part I: PL/SQL Fundamentals

- Chapter 1, “Oracle PL/SQL Development Overview,” explains the history and background of PL/SQL and describes the Oracle development architecture. The history and background section explains how SQL is the primary interface, and how PL/SQL extends the behavior of SQL with a built-in imperative programming language, enables the implementation of object-relational features, and allows DBAs and developers to exploit the power of the Oracle 12c Database. The Oracle development architecture section covers how the SQL interface works as an interactive and call command-line interface (CLI), and how two-tier and n-tier models work with the Oracle Database 12c database.
- Chapter 2, “New Features,” introduces the Oracle Database 12c SQL and PL/SQL new features. This chapter assumes you have a background in the Oracle Database 11g features. The new SQL features cover invisible and identity columns, expanded length of the VARCHAR2 data type, and enhanced outer join operations. The new PL/SQL features cover invoker rights result cache functions, while listing PL/SQL callers, new error stack management features, embedding functions in the SQL WITH clause, and using local PL/SQL data types in embedded SQL statements.
- Chapter 3, “PL/SQL Basics,” explains and provides examples of basic features of the PL/SQL programming languages. This chapter covers PL/SQL block structures, behaviors of variables in blocks, basic scalar and composite data types, control structures, exceptions, bulk operations, functions, procedures, packages, transaction scopes, and database triggers. You will find examples of all basic elements of PL/SQL syntax in Chapter 3. It’s also the best place to start if you would need a review or introduction to the basics of how you write PL/SQL programs.
- Chapter 4, “Language Fundamentals,” covers lexical units (delimiters, identifiers, literals, and comments) and variable and data types. In Chapter 4, you learn the basic building blocks of PL/SQL program units. You also learn what data types are available and how you declare variables of these data types. The subsequent chapters assume you know what data types are available and how to declare them in anonymous and named PL/SQL blocks, which makes it an important chapter to read or pursue before digging into the core features of the PL/SQL language.
