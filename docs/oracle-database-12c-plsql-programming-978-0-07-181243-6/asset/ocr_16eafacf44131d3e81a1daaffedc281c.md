# # Compound Triggers

Compound triggers acts as both statement- and row-level triggers when you insert, update, or delete data in a table. As mentioned, compound triggers contain a global trigger state and four timing blocks. You can use a compound trigger to capture information at four timing points: (a) before the firing statement, (b) before each row change from the firing statement, (c) after each row change from the firing statement, and (d) after the firing statement. You can use these types of triggers to audit, check, save, and replace values before they are changed when you need to take action at both the statement and row event levels.

Prior to compound triggers, you had to go to great lengths to mimic this behavior and you ran the risk of a memory leak with the failure of an `AFTER STATEMENT` trigger. A compound trigger functions like a multithreaded process. There is a declaration section for the trigger as a whole, and each _timing point section_ has its own local declaration section. Timing point sections are subordinate trigger blocks of the compound trigger.

You can use a compound trigger when you want the behavior of both statement-level and row-level triggers. Compound triggers can be defined on either a table or a view. Compound triggers don't support filtering actions with the `WHEN` clause or the use of the autonomous transaction `PRAGMA`. You can use the `UPDATE OF column_name` filter as a governing event in updates. Also, the firing order of compound triggers is not guaranteed because they can be interleaved (_mixed between_) with the firing of stand-alone triggers.

![](bbox=[0.092, 0.466, 0.156, 0.508])

**TIP**
You can always call out to a stored function or procedure that runs autonomously.

Compound triggers don't support an `EXCEPTION` block, but you can implement `EXCEPTION` blocks in any of the subordinate timing point blocks. The `GOTO` command is restricted to a single timing point block, which means you can't call between timing blocks. You can use the `:new` and `:old` pseudo-records in the row-level statement blocks but nowhere else.

The minimum implementation of a compound trigger requires that you implement at least one timing point block. Only DML statements trigger compound triggers. Also, compound triggers don't fire when (a) the DML statement doesn't change any rows and (b) the trigger hasn't implemented at least a `BEFORE STATEMENT` or `AFTER STATEMENT` block. Compound triggers have significant performance advantages when your DML statements use bulk operations.

The prototype for a compound trigger is

```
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
```
```