# The new logging version of the trigger is

```
SQL> CREATE OR REPLACE TRIGGER contact_insert_t1
2 BEFORE INSERT ON contact
3 FOR EACH ROW
4 REFERENCING new AS myNew
5 WHEN (REGEXP_LIKE(:myNew.last_name, ' '))
6 DECLARE
7 /* Declare local variables. */
8 lv_name_submitted VARCHAR2(20);
9 lv_name_modified VARCHAR2(20);
10
11 /* Declare trigger as an autonomous transaction. */
12 PRAGMA AUTONOMOUS_TRANSACTION;
13 BEGIN
14 /* Assign submitted last name. */
15 lv_name_submitted := :myNew.last_name;
16
17 /* Enforce hyphenated names. */
18 :myNew.last_name := REGEXP_REPLACE(:myNew.last_name, ' ', '-', 1, 1);
19
20 /* Assign modified last name. */
21 lv_name_modified := :myNew.last_name;
22
23 /* Autonomous transaction writes before and after values. */
24 INSERT INTO log_name_change
25 ( name_submitted
26 , name_modified )
27 VALUES
28 ( lv_name_submitted
29 , lv_name_modified );
30
31 /* Commit the write. */
32 COMMIT;
33 END contact_insert_t1;
34 /
```

Line 4 uses the REFERENCING clause to rename the new pseudo-record to myNew, which is actually case insensitive, so :myNew would work as well. Line 5 now checks for the myNew.last_name value, which reflects the renaming of the new pseudo-record.

Line 12 uses the PRAGMA AUTONOMOUS_TRANSACTION (precompiler directive) to make the trigger body an autonomous program unit. That means that it runs in its own transaction scope. A ROLLBACK statement after the INSERT statement would only undo the insert into the contact table, not the insert into the log_name_change table. Line 32 commits the write to the log_name_change table, and committing the write is required any time you implement an autonomous trigger body.