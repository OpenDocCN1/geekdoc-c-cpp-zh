
The analyzed output from the returned user_dependencies table is displayed in the following illustration. The pf function has a direct hard dependency on the pipelined package and two direct hard dependencies on the contact and member tables. The two tables are referenced in the FROM clause of the CURSOR declared in the pf function.

| NAME | TYPE | REFERENCED_NAME | REFERENCED_DEPENDENCY |
| :--- | :--- | :--- | :--- |
| PF | FUNCTION STANDARD | PACKAGE | HARD |
| PF | FUNCTION SYS_STUB_FOR_PURITY_ANALYSIS | SYSTEM | HARD |
| PF | FUNCTION PITR | SYSTAB | HARD |
| PF | FUNCTION CONTEXT | TABLE | HARD |
| PF | FUNCTION MEMBER | TABLE | HARD |
| PF | FUNCTION PIPELINED | PACKAGE | HARD |

6 rows selected.

These dependencies are set because of the cursor in the pf function.

This dependency is on record type found in the package specification.

This section has shown you how to find the dependencies between stored programs. The combination of the two sources should enable you to determine what your dependencies are and their respective frequency.

## Comparing Validation Methods: Timestamp vs. Signature

Stored programs are validated or invalidated by using a timestamp or signature method. The timestamp method is the default for most Oracle databases. The timestamp method compares the last_ddl_time column, which you can check in the DBA_OBJECTS or USER_OBJECTS view. When the base object has a newer timestamp than that of the dependent object, the dependent object will be recompiled.

Dates and timestamps always provide some interesting twists and turns. When you are working in a distributed situation and the two database instances are in different time zones, the comparison may be invalid. You may also encounter unnecessary recompilations when distributed servers are in the same time zone. Dependent objects are compiled even when the change in the last_ddl_time column didn't result in a change of the base object.

Another complication with timestamp validation occurs when PL/SQL is distributed between the server and Oracle Forms. In this case, a change in the base code can't trigger recompilation because it isn't included in the runtime version of the Oracle Form.

The alternative to timestamp validation is the signature method. This method works by comparing the signature of schema-level and package-level functions and procedures. You must alter the database as a privileged user to convert the database to signature method validation. You would use the following command syntax:

```
ALTER SYSTEM SET REMOTE_DEPENDENCIES_MODE = SIGNATURE;
```

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_415_0.png)

NOTE You must hold the ALTER SYSTEM privilege to issue this command.

This command changes the `remote_dependencies_mode` parameter in your `spfile.ora` or `pfile.ora` configuration file. If you want the change to be permanent, you should change it in your configuration file.

Signature method works by checking whether the base object signature changes between compilation events. If there is a change, it will force compilation of dependent packages. You can find the signature information in the `CDB_ALL`, `DBA_ALL` and `USER_ARGUMENTS` views.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_416_0.png)

**NOTE** Remote procedure calls may raise an ORA-04062 exception when a remote database uses timestamp mode rather than signature mode.

The timestamp method is ideal for centralized environments. The signature method is sometimes more effective for centralized development environments but generally is a preferred solution in distributed database applications.

## Review Section

- You can use the database catalog to discover the presence and status of functions, procedures, and packages.
- The DESCRIBE command lets you see the published functions and procedures of both stand-alone packages and package units.
- Oracle supports two validation methods for functions, procedures, and packages: the timestamp method and the signature method.
- The timestamp method of validation does not work well when the servers use different time zones, and you should switch to the signature method of validation when working in a distributed situation.

## Summary

This chapter has shown you why packages are the backbone of Oracle Database 12c application development. You've learned how to group functions and procedures into libraries that include overloading. You've also learned the difference between package and local variables, types, and components, and you've seen how to plan and manage these features.

## Mastery Check

The mastery check is a series of true-or-false and multiple-choice questions that let you confirm how well you understand the material in the chapter. You may check Appendix I for answers to these questions.

## True or False:

- 1. Package specifications can define only functions and procedures.
- 2. Package bodies can define variables, data types, functions, and procedures.
- 3. You define functions or procedures in package specifications and implement them in package bodies.
- 4. You define function stubs and provide their implementations in package bodies.
- 5. A forward reference is required for any function or procedure to avoid inadvertent use before its implementation in the package body.
- 6. A grant of EXECUTE on a package lets a user in another schema run a definer rights package against the definer's local data.
- 7. A SYNONYM provides an alias for a privilege.
- 8. A package must contain all autonomous and non-autonomous functions and procedures.
- 9. A package maintains a variable's value until it's aged out of the SGA or you issue a FLUSH VARIABLE variable_name statement.
- 10. You query a serially reusable package from a SELECT statement.

## Multiple Choice:

- 11. Which of the following is a PRAGMA (precompiler directive) reserved to packages? (Multiple answers possible)
  - A. AUTONOMOUS_TRANSACTION
  - B. AUTO_TRANSACTION
  - C. SERIALLY_REUSABLE
  - D. EXCEPTION_INIT
  - E. ACCESSIBLE_BY

- 12. Which of the following can be defined in a package specification? (Multiple answers possible)
  - A. An object type
  - B. A record type
  - C. A function
  - D. A procedure
  - E. An autonomous function

- 13. Which of the following is a publically accessible variable? (Multiple answers possible)
  - A. A variable declared in a function of a package
  - B. A variable declared in a procedure of a package
  - C. A variable declared in a package specification
  - D. A variable declared in a package body outside of a function or procedure
  - E. All of the above

- 14. Which of the following support overloading? (Multiple answers possible)
  - A. Stand-alone functions
  - B. Stand-alone procedures
  - C. Functions declared in the package specification
  - D. Procedures declared in the package specification
  - E. Functions declared in the package body

- 15. Which of the following guarantees variables are fresh each time you call a package? (Multiple answers possible)
  - A. Declaring the variables in an autonomous function
  - B. Declaring the variables in a local procedure
  - C. Declaring the variables in a local function
  - D. Declaring the variables outside a function or procedure in a package body
  - E. Declaring the variables outside a function or procedure in a package specification

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_419_0.png)

## CHAPTER 10

### Large Objects

Large objects (LOBs) are powerful data structures that let you store text, images, music, and video in the database. Oracle Database 11g dramatically changed the LOB landscape by reengineering how large objects work. Oracle Database 12c builds upon those changes by optimizing the engines that support LOBs. They're now faster and more secure (SecureFiles). You can now define Binary LOB (BLOB), Character LOB (CLOB), or National Character LOB (NCLOB) columns in SecureFiles when you create a table or alter it.

LOBs can hold up to a maximum of 8 to 128 terabytes, depending on how you configure your database's db_block_size parameter. Oracle Database 12c lets you set db_block_size to a value of 2KB to 32KB. The values are multiples of two—2KB, 4KB, 8KB, 16KB, and 32KB. The default value for db_block_size is 8KB. This formula sets the maximum size of large objects in an instance:

```
Maximum size = (4GB - 1) * db_block_size
```

You can find your database instance's maximum LOB size with a call to the dbms_lob package get_storage_limit function. You can store these LOBs in BLOB or CLOB variables or columns, or you can store them outside the database as BFILE (binary file) columns. BFILE columns actually store a locator that points to the physical location of an external file. The "Large Strings" section in Appendix B covers the storage syntax for LOBs. LOBs are stored in segments within the database, which are effectively rows in specialized tables.

Oracle Database 11g, Release 2, added new methods to the dbms_lob package to support SecureFiles. While this chapter focuses on LOB management, it limits the coverage of SecureFiles to only the new methods in the dbms_lob package. You can read more about SecureFiles by consulting the Oracle Database SecureFiles and Large Objects Developer's Guide 12c Release.

This chapter explains how to use PL/SQL to work with the different LOB data types. It covers these topics:

- Working with internally stored large object types
- Reading files into internally stored columns
- Working with binary files (BFILES)
- Understanding the dbms_lob package

The concepts governing how you use BLOB, CLOB, and NCLOB data types are very similar. That's why you'll examine how to work with internally stored large object types first. Then, you'll work with reading large files into internally stored CLOB and BLOB data types. CLOB and NCLOB data types are covered first since they let you focus on managing transactions with large blocks of text. The BLOB data type comes second because the concepts build on those presented for character large objects. BLOBs store binary documents, like Adobe PDF (Portable Document Format) files, images, and movies, inside the database. Access and displaying of the BLOB files is supplemented by using the PHP programming language to render images in web pages.

After your introduction to internally managed LOBs, you'll learn how to set up, configure, read, and maintain BFILE data types. They require more effort in some ways because the catalog only stores locator data, and you have to guarantee their physical presence in the file system. The dbms_lob package is discussed last because not all the functions are necessary to show how to use large objects. Each section builds on the former, but you should be able to use each section as a quick reference, too.
