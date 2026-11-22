# ORA_PARTITION_POS

The ORA_PARTITION_POS function takes no formal parameters. The function returns the numeric position with the SQL text where you can insert a partition clause. This is only available in an INSTEAD OF CREATE trigger.

You can use the following, provided you add your own partitioning clause:

```
DECLARE
   sql_text    ORA_NAME_LIST_T;
   sql_stmt    VARCHAR2(32767);
   partition   VARCHAR2(32767) := 'partitioning_clause';
BEGIN
   FOR i IN 1..ora_sql_txt(sql_text) LOOP
      sql_stmt := sql_stmt || sql_text(i);
   END LOOP;
   sql_stmt := SUBSTR(sql_text,1,ORA_PARTITION_POS - 1) || '
      partition ' || SUBSTR(sql_text,ORA_PARTITION_POS);
   /* Add logic to prepend schema because it runs under SYSTEM. */
   sql_stmt := REPLACE(UPPER(sql_stmt), 'CREATE TABLE '
      ,'CREATE TABLE '||ora_login_user||'.');
   EXECUTE IMMEDIATE sql_stmt;
END;
```

The coding sample requires that you grant the owner of the trigger the CREATE ANY TRIGGER privilege. You should consider a master privileged user for your application and avoid using the system schema.

# ORA_PRIVILEGE_LIST

The ORA_PRIVILEGE_LIST function takes one formal parameter. The formal parameter is also returned because it is passed by reference as an OUT mode list of VARCHAR2 variables. The formal parameter data type is defined in the dbms_standard package as ora_name_list_t. The ora_name_list_t is a table of VARCHAR2 (64) data type. The function returns the number of elements in the list indexed by a PLS_INTEGER data type. The priv_list contains the list of privileges or roles granted by the triggering event.

You can use it like this:

```
DECLARE
   priv_list   DBMS_STANDARD.ORA_NAME_LIST_T;
   counter     PLS_INTEGER;
BEGIN
   IF ORA_SYSEVENT = 'GRANT' OR ORA_SYSEVENT = 'REVOKE' THEN
      counter := ora_privilege_list(priv_list);
   END IF;
END;
```

Line 5 illustrates inclusionary logic from Chapter 5, and many developers write code like this because line 5 feels it's clearer. I'd suggest there's a better way. You can replace line 5 with a lookup operator, like this:

```
5 IF ORA_SYSEVENT IN ('GRANT', 'REVOKE') THEN
```