The WHILE loop guard on entry checks whether the current value is less than the last value (also the maximum value). Line 23 increments the current index to the next available value, which may mean one, two, or more. The NEXT function takes the current index value to find the next index value.

The hard way to iterate across a collection with a sparse index uses increment-by-one logic and a CONTINUE, GOTO, or IF statement to skip over logic when an index value is missing, as shown in the following sample program:

```
SQL> DECLARE
  2  /* Declare a local counter variable. */
  3  lv_counter   INTEGER := 0;
  4  
  5  /* Declare a local table collection. */
  6  lv_table     SQL_TABLE :=
  7      sql_table('Aragorn', 'Faramir', 'Boromir');
  8  BEGIN
  9  /* Remove the lead element of a table collection. */
 10  lv_table.DELETE(1);
 11  
 12  /* Check pseudo index value less than last index value. */
 13  WHILE (lv_counter <= lv_table.LAST) LOOP
 14  /* Increment the index counter. */
 15  lv_counter := lv_counter + 1;
 16  
 17  /* Check whether the index returns a value. */
 18  IF lv_table.EXISTS(lv_counter) THEN
 19  dbms_output.put_line(
 20  'Values [' || lv_counter || '] ' || lv_table(lv_counter) || ' ');
 21  END IF;
 22  END LOOP;
 23  END;
 24  /
```

Line 3 declares the lv_counter variable and sets the initial value to 0, but line 10 deletes that element. Line 13 checks whether the counter value is less than or equal to the last numeric index value before entering the loop. Line 18 checks if an index value references an element in the collection. It only prints output when the element is found.

The first example works best for sparsely populated indexes. The second example, minus the check for a valid index value, works best for densely populated indexes.

Let's look at reimplementing this as an associative array (previously called PL/SQL tables or index-by tables) collection. Recall that we have two options: implement a local table collection or implement a package-level table collection. Any user with execute privileges on the package where you define a table data type can use a package-level variable.