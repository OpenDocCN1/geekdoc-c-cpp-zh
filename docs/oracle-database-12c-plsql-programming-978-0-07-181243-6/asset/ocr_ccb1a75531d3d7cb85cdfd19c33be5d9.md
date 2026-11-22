Line 6 declares an empty lv_table collection because the pv_table call parameter may hold a null value. Initializing the lv_table collection prevents raising an uninitialized collection error.

Line 10 checks whether the pv_table call parameter holds at least one member. It uses the EXISTS function with what should be the first index value of the local collection. We make that check because there's no sense assigning an empty collection to the local lv_table collection variable. While the EXISTS function works by using the first index value as a call parameter, it's a better practice to use an IS NOT EMPTY comparison operator, like

```
IF pv_table IS NOT EMPTY THEN -- The BEST PRACTICE always!
```

You ask, “Why is it a better practice?” That’s a great question. The answer is tricky, and it is specific to table collections. While varray and table indexes start out at 1, and they are densely populated with sequential integers, it’s possible to delete elements. Deleting elements creates gaps in the sequence of index values. That’s why checking for the first element may or may not work. All it does is check whether the first element is present. That’s not what you want to know in this type of comparison. You want to know whether a table collection is populated. That’s why you should always use the IS EMPTY comparison operator to check whether a table collection is populated.

You can add an element to an ADT that is nested inside a table when you call the add_an_element function inside an UPDATE statement. The following UPDATE statement show you how to add a new element to a nested ADT inside the employee table (the employee table is defined in the “Nested Table Updates” section of Appendix B).

```
SQL> UPDATE TABLE (SELECT e.home_address
  2 FROM employee e
  3 WHERE e.employee_id = 1) e
  4 SET e.street_address = add_an_element(e.street_address, 'Suite 622')
  5 , e.city = 'Oakland'
  6 WHERE e.address_id = 1;
```

Line 4 calls the add_an_element function with the original street_address ADT column value and a string literal value. Line 4 then assigns the function result to the street_address ADT column. You also can write an update function to change an ADT column value (see Appendix B for an example), and a delete function to remove an element from an ADT column.

Line 15 verifies the pv_element value is not null. It extends space for the table collection and assigns the pv_element value to the collection on lines 17 and 18. You can test the add_element function in a query, like

```
SQL> SELECT column_value AS "Dinedain"
  2 FROM TABLE(add_element(sql_table('Faramir','Boromir')
  3 ,'Aragorn'))
  4 ORDER BY 1;
```

It prints the ordered set:

```
Dinedain
----------
Aragorn
Boromir
Faramir
Paramir
```