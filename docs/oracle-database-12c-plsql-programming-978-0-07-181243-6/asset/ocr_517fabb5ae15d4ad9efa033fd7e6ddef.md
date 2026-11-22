```
13   lv_suit(4) := 'Spade';
14
15   /* Loop through a densely populated indexed collection. */
16   FOR i IN lv_suit.FIRST..lv_suit.LAST LOOP
17     dbms_output.put_line(lv_suit(i));
18   END LOOP;
19   END;
20  /
```

Lines 10 through 13 assign the suits of a deck of cards to the associative array of card suits. Line 17 prints the elements of the lv_suit associative array.

Having covered the basics, let's revisit an associative array of an object type. You create the necessary suit_object object type like this:

```
SQL> CREATE OR REPLACE
 2  TYPE suit_object IS OBJECT
 3   ( suit VARCHAR2(7) );
 4  /
```

The suit_object mimics the scalar data type used in the two previous programs. Staying as close as possible to the preceding two examples, the following shows you how to implement a numerically indexed associative array of an object type:

```
SQL> DECLARE
  2  /* Define an associative array of an object type. */
  3  TYPE suit_table IS TABLE OF suit_object
  4   INDEX BY BINARY_INTEGER;
  5
  6  /* Declare an associative array. */
  7  lv_suit SUIT_TABLE;
  8
  9  BEGIN
 10 /* Populate elements of the associative array. */
 11 lv_suit(1) := suit_object('Club');
 12 lv_suit(2) := suit_object('Heart');
 13 lv_suit(3) := suit_object('Diamond');
 14 lv_suit(4) := suit_object('Spade');
 15
 16 /* Read the object type contents. */
 17 FOR i IN 1..lv_suit.COUNT LOOP
 18   dbms_output.put_line(lv_suit(i).suit);
 19 END LOOP;
 20
 21 END;
 22 /
```

Lines 3 and 4 define the local associative array. Line 7 declares the lv_suit variable as an associative array. You should note that the declaration of the lv_suit variable doesn't use a constructor function. That's because only the elements of the associative array are constructed. Lines 10 through 13 assign constructed instances of the suit_object to the numerically indexed elements of the associative array. The “Associative Arrays of Composite Data Types” section later in this chapter covers how you work with elements of composite data types.