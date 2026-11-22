| Operation | Read Committed | Serializable |
| :--- | :--- | :--- |
| Dirty write | Not possible | Not possible |
| Dirty read | Not possible | Not possible |
| Nonrepeatable read | Possible | Not possible |
| Phantoms | Possible | Not possible |
| Row-level locking | Yes | Yes |
| Reads block writes | No | No |
| Writes block reads | No | No |
| Row-level blocking writes | Yes | Yes |

TABLE A-2. Oracle Read-Committed vs. Serializable Transactions

The FOR UPDATE clause locks only rows touched by a statement, which differs from the LOCK TABLE command, which locks all rows in the table. You also have the FOR UPDATE WAIT n (seconds), which tells Oracle to wait for n seconds when a lock already exists. If the existing lock still exists at the end of the n seconds, the connection is lost.

Following are the five valid lock modes:

+   **ROW EXCLUSIVE** The least restrictive lock level, allows for row sharing. It also prevents users from locking the entire table for exclusive access. ROW EXCLUSIVE locks are automatically obtained by any INSERT, UPDATE, or DELETE statement.

+   **ROW SHARE** While like ROW EXCLUSIVE mode, it's also known as SHARE UPDATE mode. The ROW SHARE permits concurrent access to locked tables but prohibits users from locking any table for exclusive access.

+   **SHARE** Allows SELECT statements but prohibits other updates to a locked table.

+   **SHARE ROW EXCLUSIVE** Like SHARE mode, it lets you prevent other users from locking tables in SHARE mode. It does allow others to look at any rows in the SHARE ROW EXCLUSIVE table.

+   **EXCLUSIVE** The most restrictive level, prevents all DML activities other than SELECT statements.

# Definer Rights and Invoker Rights

The definer rights model is the default for Oracle Database 12c, but Oracle also supports the invoker rights model. Definer rights approaches are best suited to centralized database architectures, while invoker rights repositories best support distributed database models with a common shared code base.

# Definer Rights

A centralized data repository is synonymous with the definer rights model. The definer owns all objects that it creates and holds the right to query them and transact with them. A definer can also grant rights on the tables, views, and stored programs to other users. Stored programs run with the