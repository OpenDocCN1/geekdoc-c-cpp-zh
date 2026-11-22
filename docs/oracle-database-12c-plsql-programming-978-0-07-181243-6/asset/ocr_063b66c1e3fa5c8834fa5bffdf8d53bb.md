The employee table holds a nested table of the address_type, which in turn holds a nested table of street_address, as shown next:

```
SQL> CREATE TABLE employee
  2   ( employee_id   NUMBER
  3   , first_name    VARCHAR2(20)
  4   , middle_name   VARCHAR2(20)
  5   , last_name     VARCHAR2(20)
  6   , home_address  ADDRESS_LIST)
  7   NESTED TABLE home_address STORE AS address_table
  8   (NESTED TABLE street_address STORE AS street_table);
```

Line 7 defines the nested table storage for the address_type, associated with the home_address column. The parentheses on line 8 indicate that the nested table for street_address is part of the previous nested table (or a multilevel collection). Embedding one table collection inside another is a form of type chaining, which becomes more noticeable when you unnest the data in a query. There's an internally managed link that connects the employee table with the nested home_address table and another link that connects the street_address table to the home_address column (or nested table).

It's also possible to construct the nested collection differently when you need to create the multilevel collection for access through the OCI collection functions. You can store the nested collection as a locator value by appending the RETURN AS LOCATOR clause, as shown:

```
SQL> CREATE TABLE employee
  2   ( employee_id   NUMBER
  3   , first_name    VARCHAR2(20)
  4   , middle_name   VARCHAR2(20)
  5   , last_name     VARCHAR2(20)
  6   , home_address  ADDRESS_LIST)
  7   NESTED TABLE home_address STORE AS address_table
  8   (NESTED TABLE street_address STORE AS street_table
  9   RETURN AS LOCATOR);
```

Line 9 designates that retrieving data from the nested table can use a locator reference, but you can also ignore the locator reference with a performance loss. Locator references allow you to recover the contents of nested tables more quickly, so they should be your choice when the nested collection has a large number of elements. You use a NESTED_TABLE_GET_REFS hint when writing a query that uses the locator references, which is shown in the “Unnesting Queries” section later in this appendix.

Although you've seen how to implement nested tables, they're complex and not very flexible to changing business requirements. Use them only when they meet a specific need that can't be met by normal primary-to-foreign key relationships. For more information on nested tables, check the Oracle Database SQL Language Reference 12c Release.

# Constraints

Table constraints can apply to a single column or against multiple columns. That's because table constraints are defined by their position in the CREATE TABLE statement syntax. They occur after the last column definition. However, that really makes them out-of-line syntax. Table constraints apply against multiple columns or impose a unique constraint across rows.