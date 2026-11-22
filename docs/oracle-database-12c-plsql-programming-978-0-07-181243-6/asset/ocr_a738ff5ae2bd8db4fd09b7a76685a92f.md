The next INSERT statement inserts a second record in the employee table. It differs because there's no street_address instance value inserted for Wile E. Coyote (he's too busy chasing the Road Runner). The omission of a street_address instance helps to demonstrate the difference between unnesting queries with or without collection instance values in the “Unnesting Queries” section later in this appendix.

```
SQL> INSERT INTO employee
  2   ( employee_id
  3   , first_name
  4   , middle_name
  5   , last_name
  6   , home_address )
  7   VALUES
  8   ( employee_seq.nextval
  9   , 'Wile'
 10   , 'E.'
 11   , 'Coyote'
 12   , address_list(
 13   address_type( 1
 14   , NULL
 15   , 'Phoenix'
 16   , 'AZ'
 17   , '85077'))));
```

Line 14 enters a null instead of inserting an instance of the street_list data type. A null differs from an empty instance. An empty instance occurs when the object type’s attributes (or fields) are all null. More or less, as qualified in Chapter 11, persistent object types have three possible states—null, empty, or constructed. Null instances require a special operation when you want to show the containing table or collection values matched against a null record. I’ve put that code in the “Unnesting Queries” section later in this appendix.

# Multiple-Table Inserting Statements

As mentioned earlier, Oracle SQL syntax provides you with the ability to perform multiple table inserts with the INSERT statement. A multiple-table INSERT statement can be useful when you receive an import source file that belongs in more than one table. There are some caveats with this type of multiple-table insert. There must be a one-to-one map between all the data in the same row. When you have a one-to-many relationship between columns in the single import source table, the MERGE statement is a better solution, as shown in Chapter 11.

The prototype for the multiple-table INSERT statement is

```
INSERT [ALL | FIRST]
[WHEN comparison_clause THEN ]
INSERT INTO table_name_1
( column_list )
VALUES
( value_list )
[WHEN comparison_clause THEN ]
INSERT INTO table_name_2
( column_list )
VALUES
```