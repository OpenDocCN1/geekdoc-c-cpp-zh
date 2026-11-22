# DBMS_SQL Grants and Privileges

The dbms_sql package is owned by the SYS schema. It is sometimes necessary to grant permissions to the SYSTEM user first. Then, you can grant permissions to the individual users rather than provisioning them through roles. You generally need access to the dbms_sql and dbms_sys_sql packages.

You grant permissions from the SYS account to the SYSTEM user with the following two statements:

```
GRANT EXECUTE ON dbms_sys_sql TO system WITH GRANT OPTION;
GRANT EXECUTE ON dbms_sql TO system WITH GRANT OPTION;
```

After granting the proper privileges to the SYSTEM user, you can grant them to your c##plsql CDB or video PDB user to run the sample programs. You grant the following privileges as the system user:

```
GRANT EXECUTE ON sys.dbms_sys_sql TO plsql;
GRANT EXECUTE ON sys.dbms_sql TO plsql;
```

You should now be able to run the scripts in this file, provided you've also installed the video store example discussed in the Introduction to this book.

Oracle qualifies four types of dynamic SQL statements. You use certain functions and procedures with each method type. Table 13-1, introduced in the “Native Dynamic SQL (NDS)” section earlier, lists the methods, their definitions, and the dbms_sql functions and procedures that you use with each.

The next four subsections examine the dbms_sql package. The first three demonstrate the features and use of dynamic SQL with the dbms_sql package. The last section documents the package constants, types, functions, and procedures.

# Dynamic Statements

This section shows you how to run dynamic statements. These statements are static when you define your programs. They are constructed at runtime. They require dynamic execution for different reasons. These types of statements implement Method 1 from Table 13-1.

You write DDL statements in dynamic SQL to avoid failures during compilation. An example would be a statement that should perform only when an object exists. Without dynamic SQL statements, the program unit could fail due to missing objects in the database.

The reasons for using dynamic DDL statements differ. More often than not, the purpose is tied to checking something in the current session before you perform a statement. For example, you may need to read the CLIENT_INFO value from the session to check for authentication, roles, and privileges in an end-user application.

The subsections demonstrate dynamic DDL and DML statements, respectively.

# Dynamic DDL Statements

A frequently performed task in stand-alone scripts is to check whether something is in the database before you act on it. You don't want to run a DROP statement on a table or sequence that doesn't exist.