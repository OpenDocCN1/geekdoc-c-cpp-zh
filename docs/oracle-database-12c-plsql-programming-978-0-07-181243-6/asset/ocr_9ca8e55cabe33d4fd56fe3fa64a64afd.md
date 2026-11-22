# Create a Generic PDB Oracle User

In this sample code, you create a student PDB Oracle user/schema with a minimum set of permissions. Before you can make these changes, you need to either connect as the ADMIN user for the PDB or use ALTER SESSION to change the context to the PDB as the container sysdba account.

You change context to the standard sample database pdborcl PDB with this syntax:

```
SQL> ALTER SESSION SET container=pdborcl;
```

The following example shows you how to create a student Oracle user/schema with a minimum set of permissions. First, create the PDB student account (or have your DBA create it):

```
SQL> CREATE USER student IDENTIFIED BY student
2 DEFAULT TABLESPACE pdb_users QUOTA 50M ON pdb_users
3 TEMPORARY TABLESPACE temp;
```

This is a limited account because you can consume only up to 50MB of space in the users tablespace, which is available in all sample Oracle databases. A tablespace is a logical unit that can contain one or more users and one or more physical data files where those users can read and write data. Tablespaces can include one to many physical files, and the size of the tablespaces is constrained by the space available in these files. You can learn more about tablespaces in the Oracle Database 12c DBA Handbook (Oracle Press, 2014).

Next, you should grant several privileges to the student PDB user. The Data Control Language (DCL) provides the GRANT command to perform this task. The GRANT command enables an authorized user to assign roles and privileges to other users. The following example uses privileges, which are provided as comma-separated lists:

```
SQL> GRANT create cluster, create indextype, create operator
2 , create procedure, create sequence, create session
3 , create table, create trigger, create type
4 , create view, unlimited tablespace TO student;
```

The grant extends the permission to connect to the database through the CREATE SESSION privilege.

This section explains how you can dynamically configure your environment to suit your needs for each connection, configure SQL*Plus to remember settings for every connection, discover features through the interactive help menus, and shell out of or exit the SQL*Plus environment.

# Configuring SQL*Plus Environment

You can configure your SQL*Plus environment in two ways. One requires that you configure it each time that you start a session (dynamically). The other requires that you configure the glogin.sql file, which is the first thing that runs after a user authenticates and establishes a connection with the database. The caveat to modifying the glogin.sql file is that any changes become universal for all users of the Oracle Database installation. Also, only the owner of the Oracle account can make these changes.