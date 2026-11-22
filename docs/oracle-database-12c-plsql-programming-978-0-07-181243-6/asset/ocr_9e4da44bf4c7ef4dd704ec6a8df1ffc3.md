You can modify the original or subsequent logging trigger to prevent somebody from updating the last_name column with a white space. You actually can prevent that in a single trigger by using the inclusion OR operator, like

```
```sql
SQL> CREATE OR REPLACE TRIGGER contact_insert_t1
2   BEFORE INSERT OR UPDATE OF last_name ON contact
3   FOR EACH ROW
4   WHEN (REGEXP_LIKE(new.last_name, ''))
5   BEGIN
6     :new.last_name := REGEXP_REPLACE(:new.last_name, ' ', '-', 1, 1);
7   END contact_insert_t1;
8   /
```
```

Line 2 ensures the trigger is fired on any INSERT statement and only for UPDATE statements that change the last_name column. It is always better to build triggers that work with multiple DML events when you take the same or similar type of action. You also can build single triggers to perform different tasks, and my opinion is that it's generally a better practice to minimize the number of triggers where possible.

Let's say the business case assumes an INSERT statement of a multiple-name first_name or nonhyphenated last_name is an error of omission, and a trigger should correct the error. That means you don't surface the problem to the business user when they make the mistake. A second business rule identifies that any attempt to update the first_name column with multiple names or the last_name column with a nonhyphenated last name is an error of commission. That means you do want to surface the violation of the business rules directly to the business user attempting the action.

A single trigger can manage these different rules for the INSERT and UPDATE statements. It accomplishes it by leveraging the INSERTING and UPDATING functions (covered in Table 12-3 later in the chapter). Here's the trigger implementation to achieve these two behaviors:

```
```sql
SQL> CREATE OR REPLACE TRIGGER contact_insert_t
2  BEFORE INSERT OR UPDATE OF first_name, last_name ON contact
3  FOR EACH ROW
4  WHEN (REGEXP_LIKE(new.last_name, '' ) OR REGEXP_LIKE(new.first_name, '' ))
5  BEGIN
6    /* Enforce hyphenated names. */
7    :new.last_name := REGEXP_REPLACE(:new.last_name, ' ', '-', 1, 1);
8
9    /* Selectively evaluate only insert or update actions. */
10   IF INSERTING THEN
11     :new.first_name :=
12       SUBSTR(:new.first_name
13            ,1
14            ,REGEXP_INSTR(:new.first_name, '''', 1, 1, 0, 'i')-1);
15   ELSIF UPDATING THEN
16     IF REGEXP_LIKE(:new.first_name, '' ) THEN
17       RAISE_APPLICATION_ERROR(-20099,'Updates can't use multiple names.');
18     ELSIF REGEXP_LIKE(:new.last_name, '' ) THEN
19       RAISE_APPLICATION_ERROR(-20100,'Inserts non-hyphenated last name..');
```
```