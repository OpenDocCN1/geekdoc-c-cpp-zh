| Parameter | Return type | Description of Return Value |
| :--- | :--- | :--- |
| CLIENT_INFO | VARCHAR2 | The CLIENT_INFO parameter returns a string up to 64 bytes long. It contains one or more values set by using the built-in dbms_application_info package. You should note that this context column is used by third-party applications. |
| ENTRYID | NUMBER | The ENTRYID parameter is a sequence value shared between both regular and fine-grain audit records. You cannot use this attribute in distributed queries. |
| ISDBA | VARCHAR2 | The ISDBA parameter returns an uppercase true or false based on whether the current user has DBA privileges. |
| LANG | VARCHAR2 | The LANG parameter returns an uppercase string for the ISO language abbreviation. |
| LANGUAGE | VARCHAR2 | The LANGUAGE parameter returns an uppercase string containing the language and territory, a dot, and the character set for the database. Here's an example of the output: AMERICAN_AMERICA.AL32UTF8 |
| SESSIONID | NUMBER | The SESSIONID parameter audits the auditing session identifier and cannot be used in distributed transactions. |
| TERMINAL | VARCHAR2 | The TERMINAL parameter returns the operating system identifier for the terminal running the current session. If you use it in a distributed environment SELECT statement, it returns the identifier for the local transaction. The parameter cannot be used by distributed INSERT, UPDATE, or DELETE statements. |

# TABLE C-5. USERENV Function Parameters

While you can use the USERENV function in SQL statements, the following demonstrates using the USERENV function in a PL/SQL block:

```
SQL> BEGIN
   2    dbms_output.put_line (USERENV('TERMINAL'));
   3    END;
   4    /
```

It prints the hostname for the machine, like

```
MCLAUGHLIN-DEV
```

The following sets the V$SESSION view CLIENT_INFO column:

```
SQL> CALL dbms_application_info.set_client_info('Restricted');
```