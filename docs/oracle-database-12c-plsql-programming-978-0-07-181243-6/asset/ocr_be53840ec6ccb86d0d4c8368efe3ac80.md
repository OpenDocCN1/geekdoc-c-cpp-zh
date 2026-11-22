A record data type generally contains a collection of related field elements, similar to a row in a table. That means a record structure is like a table structure, and a collection of a record structure is like an in-memory PL/SQL-only table.

Object types have both subtle differences and broad differences from record data types. The subtle difference occurs when you define a SQL object type without methods, because it creates a SQL data type that mimics a PL/SQL record type. The subtle difference for assigning data to it requires that you use a constructor function, which is just like a VALUES clause of an INSERT statement. The values must match by position and data type the list of attributes in the object type. Oracle checks the position and data type of attributes by implicitly inspecting the automatically generated default object constructor (see Chapter 11 for the details).

Before I explain the broad differences, you need to understand how and where you can define and use SQL and PL/SQL object types and PL/SQL record types. You can define object types as schema-level objects in any container or pluggable database or inside any PL/SQL declaration block. You can define record types inside any PL/SQL declaration block.

It's possible to use object and record types in an anonymous or named block that has access to the declaration block where they're defined. Object and record types are locally available when they're defined in the local declaration block. They're also available when defined in an outer declaration block for nested PL/SQL programs. Object and record types are more broadly available when they're defined in package specifications, because any PL/SQL program run by a user that has execute privileges on that package can use them.

Object types can define the data type of a column in a table, the structure of a table, the data type of a parameter in a function or procedure, and the data type of a record type from a function. Record types can also serve as parameters in stored programs or as function return types. Naturally, collections of object and record types inherit the same features and limitations as their base data types.

The broad difference between object types and record types are as follows:

+   - Object types can define column data types and table structures, while record types can't.
+   - Object types can serve as parameter data types in functions and procedures called from SQL or PL/SQL, while record types can only work in an exclusively PL/SQL call context.
+   - Collections of object types can define column data types but not table structures.
+   - Collections of object types can work in SQL and PL/SQL contexts, while collections of record types are limited to PL/SQL-only contexts.

The similarities and differences of the base data types impact how you work with collections of them. Figure 6-1 shows when you can call collections as parameters and function returns. You should notice that SQL collection data types may be consumed in SQL scope or PL/SQL scope, with one exception: an aggregate table. Aggregate tables occur whenever you return a SQL collection from a function or return a PL/SQL collection from a pipelined table function (see Chapter 8 for more details). Aggregate tables are essentially the same as result sets from SELECT statements, and that's why they have an asterisk in Figure 6-1.