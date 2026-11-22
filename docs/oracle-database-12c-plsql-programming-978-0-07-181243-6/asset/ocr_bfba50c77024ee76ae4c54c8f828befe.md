It follows:

```
SQL> DECLARE
  2   -- Declare a collection of an object type.
  3   TYPE object_list IS TABLE OF ORDER_COMP;
  4
  5   -- Initialize four objects in mixed alphabetical order.
  6   lv_obj1 ORDER_COMP := order_comp('Ron Weasley', 'Harry Potter 1');
  7   lv_obj2 ORDER_COMP := order_comp('Harry Potter', 'Harry Potter 1');
  8   lv_obj3 ORDER_COMP := order_comp('Luna Lovegood', 'Harry Potter 5');
  9   lv_obj4 ORDER_COMP := order_comp('Hermione Granger', 'Harry Potter 1');
 10   lv_obj5 ORDER_COMP := order_comp('Hermione Granger', 'Harry Potter 1');
 11   lv_obj6 ORDER_COMP := order_comp('Harry Potter', 'Harry Potter 5');
 12   lv_obj7 ORDER_COMP := order_comp('Cedric Diggory', 'Harry Potter 4');
 13   lv_obj8 ORDER_COMP := order_comp('Severus Snape ', 'Harry Potter 1');
 14
 15   -- Define a collection of the object type.
 16   lv_objs OBJECT_LIST := object_list(lv_obj1,lv_obj2,lv_obj3,lv_obj4
 17                                      ,lv_obj5,lv_obj6,lv_obj7,lv_obj8);
 18
 19   -- Swaps A and B.
 20   PROCEDURE swap (a IN OUT ORDER_COMP, b IN OUT ORDER_COMP) IS
 21     c ORDER_COMP;
 22   BEGIN
 23     c := b;
 24     b := a;
 25     a := c;
 26   END swap;
 27
 28   BEGIN
 29     -- A bubble sort.
 30     FOR i IN 1..lv_objs.COUNT LOOP
 31       FOR j IN 1..lv_objs.COUNT LOOP
 32         IF lv_objs(i).equals(lv_objs(j)) = 0 THEN
 33           swap(lv_objs(i), lv_objs(j));
 34         END IF;
 35       END LOOP;
 36     END LOOP;
 37
 38     -- Print reordered objects.
 39     FOR i IN 1..lv_objs.COUNT LOOP
 40       dbms_output.put_line(lv_objs(i).to_string);
 41     END LOOP;
 42   END;
 43   /
```

You should gain better use of the ORDER member function by consistently labeling it as equals because that mimics Java. It is a recommended solution to standardize how you deploy transient objects in your code.