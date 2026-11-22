
The row-level trigger connection_log_t1 demonstrates the proper way to write a pseudo-automatic numbering trigger for Oracle Database 10g (which becomes obsolete with the release of Oracle 12c):

```
SQL> CREATE OR REPLACE TRIGGER connection_log_t1
2 BEFORE INSERT ON connection_log
3 FOR EACH ROW
4 BEGIN
5 SELECT connection_log_s1.nextval
6 INTO :new.event_id
7 FROM dual;
8 END;
9 /
```

The connection_log_t1 trigger demonstrates managing a sequence, but it also shows you how to SELECT INTO a pseudo-field variable. You should really modify the trigger when deploying it on an Oracle Database 12c database because you no longer have to select a sequence value into a variable from the pseudo-table dual. You can simply assign it directly.

The row-level trigger connection_log_t2 demonstrates the proper way to write a pseudo-automatic numbering trigger for Oracle Database 12c:

```
SQL> CREATE OR REPLACE TRIGGER connection_log_t2
2 BEFORE INSERT ON connection_log
3 FOR EACH ROW
4 BEGIN
5 :new.event_id := connection_log_s1.nextval;
6 END;
7 /
```

The connection_log_t1 and connection_log_t2 triggers fire always, which means they fire even when you don't want them to. You lose the ability to override the sequence-based column values.

These row-level triggers illustrate two processing rules. One rule is that you must reference a pseudo-record row as an ordinary variable in the WHEN clause, because the actual trigger fires in the same memory scope as the DML transaction. The other rule is that you must reference a pseudo-row column as a bind variable inside the actual trigger scope, where it is running in a different memory space. The pseudo-rows new and old are pass-by-reference structures, and they contain your active DML session variable values when arriving at the trigger body. The new and old pseudo-record variables also receive any changes made in the trigger body when they are returned to your active DML session.

All the old pseudo-record columns are null when you execute an INSERT statement, and the new pseudo-record columns are null when you run a DELETE statement. Both new and old pseudo-records are present during UPDATE statements, but only for those columns referenced by the SET clause. Table 12-2 displays the availability of pseudo-records.

This subsection has shown you how to write row-level triggers. It demonstrated how to use the new and old pseudo-records in your WHEN clause and trigger body.

| | old | new |
|---|---|---|
| INSERT | No | Yes |
| UPDATE | Yes | Yes |
| DELETE | Yes | No |

TABLE 12-2. Pseudo-Record Availability

This section has covered how to use DML triggers and has examined both statement- and row-level trigger implementation. You should be able to use DML triggers by drawing on what you have learned in this section.

## Review Section

This section has described the following points about the Oracle Database 12c DML database trigger architecture:

- DML triggers can fire before or after an INSERT, UPDATE, or DELETE statement.
- DML triggers can be statement-level or row-level triggers.
- DML triggers can run in the same transaction scope as the INSERT, UPDATE, or DELETE statement, or they can run in an autonomous scope.
- You can support the MERGE statement by providing a INSERT or UPDATE database trigger.
- Statement-level DML triggers fire once before and after the INSERT, UPDATE, or DELETE statement.
- Row-level DML triggers can pass the record structure of any INSERT, UPDATE, or DELETE statement, which allows you to evaluate and change old and new column values.
- The WHEN clause lets you filter when a trigger fires its trigger body.
- You can sequence database triggers by using the FOLLOWS clause from Oracle Database 11g forward.
- Oracle Database 11g forward supports editioning of database triggers.
- You can use DML triggers to mimic automatic numbering in surrogate key columns. You do so by calling a sequence into the session memory, and then using the next value of the sequence as a primary key value.
- A single DML trigger can manage an INSERT, UPDATE, or DELETE event, or it can manage two or more events at the same time.

## Compound Triggers

Compound triggers acts as both statement- and row-level triggers when you insert, update, or delete data in a table. As mentioned, compound triggers contain a global trigger state and four timing blocks. You can use a compound trigger to capture information at four timing points: (a) before the firing statement, (b) before each row change from the firing statement, (c) after each row change from the firing statement, and (d) after the firing statement. You can use these types of triggers to audit, check, save, and replace values before they are changed when you need to take action at both the statement and row event levels.

Prior to compound triggers, you had to go to great lengths to mimic this behavior and you ran the risk of a memory leak with the failure of an `AFTER STATEMENT` trigger. A compound trigger functions like a multithreaded process. There is a declaration section for the trigger as a whole, and each _timing point section_ has its own local declaration section. Timing point sections are subordinate trigger blocks of the compound trigger.

You can use a compound trigger when you want the behavior of both statement-level and row-level triggers. Compound triggers can be defined on either a table or a view. Compound triggers don't support filtering actions with the `WHEN` clause or the use of the autonomous transaction `PRAGMA`. You can use the `UPDATE OF column_name` filter as a governing event in updates. Also, the firing order of compound triggers is not guaranteed because they can be interleaved (_mixed between_) with the firing of stand-alone triggers.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_561_0.png)

**TIP**
You can always call out to a stored function or procedure that runs autonomously.

Compound triggers don't support an `EXCEPTION` block, but you can implement `EXCEPTION` blocks in any of the subordinate timing point blocks. The `GOTO` command is restricted to a single timing point block, which means you can't call between timing blocks. You can use the `:new` and `:old` pseudo-records in the row-level statement blocks but nowhere else.

The minimum implementation of a compound trigger requires that you implement at least one timing point block. Only DML statements trigger compound triggers. Also, compound triggers don't fire when (a) the DML statement doesn't change any rows and (b) the trigger hasn't implemented at least a `BEFORE STATEMENT` or `AFTER STATEMENT` block. Compound triggers have significant performance advantages when your DML statements use bulk operations.

The prototype for a compound trigger is

```
CREATE [ OR REPLACE ] [EDITIONABLE | NONEDITIONABLE] TRIGGER trigger_name
FOR {INSERT | UPDATE | UPDATE OF column [, column [, ...] ] | DELETE}
ON table_name
COMPOUND TRIGGER
[BEFORE STATEMENT IS
[declaration_statement]
BEGIN
execution_statement
END BEFORE STATEMENT;]
[BEFORE EACH ROW IS
[declaration_statement]
BEGIN
    execution_statement
END BEFORE EACH ROW;}
[AFTER EACH ROW IS
    [declaration_statement]
    BEGIN
        execution_statement
    END AFTER EACH ROW;}
[AFTER STATEMENT IS
    BEGIN
        execution_statement
    END AFTER STATEMENT;]
END / [(trigger_name);]
/
```

The following example rewrites as a compound trigger the insert event row-level trigger from the earlier section “Row-Level Triggers”.

```
SQL> CREATE OR REPLACE TRIGGER compound_connection_log_t1
  2   FOR INSERT ON connection_log
  3   COMPOUND TRIGGER
  4

  5   BEFORE EACH ROW IS
  6   BEGIN IF :new.event_id IS NULL THEN
  7       :new.event_id := connection_log_s1.nextval;
  8   END IF;
  9   END BEFORE EACH ROW;
 10
 11   END;
/
```

You should note three key elements about compound triggers.

- You can't filter events in this type of trigger by using a WHEN clause.
- As mentioned, :new and :old pseudo-records are only available in the BEFORE EACH ROW and AFTER EACH ROW timing blocks.
- Variables declared in the global declaration block retain their value through the execution of all timing blocks that you've implemented.

You can collect row-level information in either the BEFORE EACH ROW timing point or the AFTER EACH ROW timing point and transfer that information to a global collection declared in the trigger body. Then, you can perform bulk operations with the collection contents in the AFTER STATEMENT timing point. If you don't write the data to another table, you could raise a “maximum number of recursive calls” error, ORA-00036.

The next example demonstrates collecting information in the row-level timing points, transferring it to a global collection, and processing it as a bulk transaction in the AFTER STATEMENT timing block. This example depends on your running the create_store.sql script,
