```
SPOOL OFF
-- End session connection.
QUIT;
```

You would call the program from a batch file in Windows or a shell script in Linux. The syntax would include the user name and password, which presents a security risk. Provided you've secured your local server and you routinely purge your command history, you would call a sample.sql script from the present working directory like this:

```
sqlplus -s student/student @sample.sql
```

You can also pass the user name and password as connection parameters, which is illustrated in the following sample:

```
SET VERIFY OFF
SPOOL demo.txt
CONNECT g1/g2
SELECT USER FROM dual;
SPOOL OFF
QUIT;
```

The script depends on the /nolog option to start SQL*Plus without connecting to a schema. You would call it like this, providing the user name and password:

```
sqlplus -s /nolog @create_data.sql student student
```

As mentioned, there are risks to disclosing user names and passwords, because the information from the command line can be hacked from user history logs. Therefore, you should use anonymous login or operating system user validation when you want to run scripts like these.

> > NOTE
> Configuring the anonymous user account is a necessary component of working with the Oracle XDB Server. The Oracle Database 12c DBA Handbook (Oracle Press, 2014) shows you how to configure operating system user account validation in lieu of formal credentials.

# Calling PL/SQL Programs

PL/SQL provides capabilities that don't exist in SQL that are required by some database-centric applications. PL/SQL programs are stored programs that run inside a separate engine from the SQL statement engine. Their principal role is to group SQL statements and procedural logic to support transaction scopes across multiple SQL statements.

PL/SQL supports two types of stored programs: anonymous blocks and named blocks. Anonymous blocks are stored as trigger bodies and named blocks can be either stand-alone functions or procedures. PL/SQL also supports packages, which are groups of related functions and procedures. Packages support function and procedure overloading and provide many of the key utilities for Oracle databases. Oracle also supports object types and object bodies with the PL/SQL language. Object types support MEMBER and STATIC functions and procedures.