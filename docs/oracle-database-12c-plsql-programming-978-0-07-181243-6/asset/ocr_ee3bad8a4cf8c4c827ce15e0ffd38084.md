# Data Manipulation Language Triggers

DML triggers can fire before or after INSERT, UPDATE, and DELETE statements. DML triggers can be statement- or row-level activities. Statement-level triggers fire and perform a statement or set of statements once no matter how many rows are affected by the DML event. Row-level triggers fire and perform a statement or set of statements for each row changed by a DML statement.

A principal caveat of triggers that manage data changes is that you cannot use SQL Data Control Language (DCL) in them, unless you declare the trigger as autonomous. When triggers run inside the scope of a transaction, they disallow setting a SAVEPOINT or performing either a ROLLBACK or COMMIT statement. Likewise, they can't have a DCL statement in the execution path of any function or procedure that they call.

The prototype for building DML triggers is

```
CREATE [OR REPLACE] [EDITIONABLE | NONEDITIONABLE] TRIGGER trigger_name
{BEFORE | AFTER}
{INSERT | UPDATE | UPDATE OF column [, column [, ... ]] | DELETE}
ON table_name
[FOR EACH ROW
[REFERENCING
{old | new} [ROW] AS something_else
| {old | new} [ROW] AS something_else]]
[ENABLE | DISABLE]
[FOLLOWS table_name]
[WHEN (logical_expression)]
[DECLARE]
[PRAGMA AUTONOMOUS_TRANSACTION;]
declaration_statements
BEGIN
execution_statements
END [trigger_name];
/
```

Oracle Database 11g Release 2 added the EDITIONABLE or NONEDITIONABLE feature of DML triggers. It allows different trigger behaviors in various editions of the Oracle database.

The BEFORE or AFTER clause determines whether the trigger fires before or after the change is written to your local copy of the data. You can define a BEFORE or AFTER clause on tables but not on views. While the prototype shows that you can use either an INSERT, UPDATE, UPDATE OF (a column), or DELETE statement, you can also use an inclusion, OR, operator between the events. Using one OR between two events creates a single trigger that runs for two events. You can create a trigger that supports all four possible events with multiple inclusion operators.

There are two options for DML triggers. You can declare them as statement-level triggers, which are also known as table-level triggers, or you can declare them as row-level triggers.

You have a FOR EACH ROW clause, a WHEN clause, and new and old pseudo-records in row-level triggers. The FOR EACH ROW clause specifies that the trigger should fire for each row, as opposed to once per statement. The WHEN clause acts as a filter specifying when the trigger fires. Unlike when working with other stored program units, you must qualify a DECLARE block when you declare local variables, types, or cursors in a trigger.