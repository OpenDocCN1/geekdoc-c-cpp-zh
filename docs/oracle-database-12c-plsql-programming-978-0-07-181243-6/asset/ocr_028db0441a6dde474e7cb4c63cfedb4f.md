but it wouldn't do anything but add overhead because the WHERE predicate already guarantees selection of only hobbit_t rows. You would need the TREAT function when you drop the WHERE predicate because it would guarantee values are hobbit_t object types, hobbit_t subtypes, or null values. Alternatively, you would use the TREAT function together with the COLLECT function when gathering a set of object types into a collection of object types.

# A description of the new hobbit table returns:

```
SQL> DESC hobbit
Name                                      Null?    Type
----------------------------------------- -------- ----------------------------
LITTLE_FOLK                                          HOBBIT_T
```

You can no longer insert a list of values in this hobbit table like you would in any relational table. A table of an object type, like the hobbit table, requires that you only insert object type constructor calls, or what's known as a collapsed object signature. Check the "Object Data Type" section later in this appendix for details or consult the glossary for help with the terms.

You should make sure that you work with your DBA when you opt for temporary tables because the DBA might have created a special locally managed tablespace for temporary tables to minimize impacts on other tables.

![](bbox=[0.085, 0.56, 0.165, 0.61])

# CAUTION

It's a bad idea to create temporary tables without consulting the DBA about them. This will ensure that you don't inadvertently fragment the production database.

The general and basic prototype for a relational table with the CREATE TABLE statement without storage clause options follows, with Oracle Database 12c features in bold:

```
CREATE [GLOBAL] TEMPORARY TABLE [schema_name.] table_name
   (column_name [GENERATED {ALWAYS | BY DEFAULT} AS IDENTITY
      [{START WITH number | INCREMENT BY number} [NOCACHE]]]
      [DEFAULT expression | AS (virtual_expression)]
      [CONSTRAINT constraint_name constraint_type]
   | column_name data_type [INVISIBLE]
      [[DEFAULT expression | AS (virtual_expression)]
      [CONSTRAINT] constraint_name constraint_type]
   , [...]
   [CONSTRAINT constraint_name constraint_type(column_list)
   [REFERENCES table_name(column_list)]]
   [, ...]);
```

The INVISIBLE keyword must follow the data type in all cases, which means the DEFAULT expression, virtual expressions, and constraints must follow the INVISIBLE keyword.