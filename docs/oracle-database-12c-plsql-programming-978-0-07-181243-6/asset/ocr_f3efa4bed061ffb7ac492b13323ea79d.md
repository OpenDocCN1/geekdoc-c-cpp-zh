You can build a complete trigger for all DML statements by using the event function from Table 12-3. The following provides an example INSTEAD OF trigger:

```
SQL> CREATE OR REPLACE TRIGGER account_list_dml
2   INSTEAD OF INSERT OR UPDATE OR DELETE ON account_list
3   FOR EACH ROW
4   DECLARE
5   /* Anchor variable declaration. */
6   lv_source account_list.full_name%TYPE := :new.full_name;
7
8   /* Declare variables. */
9   lv_fname VARCHAR2(43);
10 lv_mname VARCHAR2(41);
11 lv_lname VARCHAR2(43);
12
13 /* Check whether all dependents are gone. */
14 FUNCTION get_dependents
15 (pv_member_id NUMBER) RETURN BOOLEAN IS
16 /* Declare a local variable. */
17 lv_rows NUMBER := 0;
18
19 /* Declare a dynamic cursor. */
20 CURSOR c
21 (cv_member_id NUMBER) IS
22 SELECT COUNT(*)
23 FROM contact
24 WHERE member_id = pv_member_id;
25
26 BEGIN
27 /* Open the cursor with the function input. */
28 OPEN c (pv_member_id);
29 FETCH c INTO lv_rows;
30
31 /* Return false when there's more than one row. */
32 IF lv_rows > 0 THEN
33 RETURN FALSE;
34 ELSE
35 RETURN TRUE;
36 END IF;
37
38 END get_dependents;
39
40 BEGIN
41 /* Take action inline with scope of DML statement. */
42 IF INSERTING THEN -- On insert event.
43 RAISE_APPLICATION_ERROR(-20000,'Not enough data for insert!');
44 ELSIF UPDATING THEN -- On update event.
45 /* Assign source variable. */
46 lv_source := :new.full_name;
47
48 -- Parse full_name for elements.
49 lv_fname := LTRIM(REGEXP_SUBSTR(lv_source,'([^ ]+) ([[:alpha:]]+)',1));
50 lv_mname := REGEXP_SUBSTR(
```