Lines 10 and 11 assign two elements to an associative array. The values are entered lowest to highest, but the indexes are ordered highest to lowest when treated as sorted strings. Lines 14 and 15 (for book formatting purposes) print the index and value of the collection for the first element of the associative array:

![](bbox=[0.106, 0.193, 0.326, 0.21])

The FIRST function is critical in finding the first index value in any collection, but its importance becomes most evident when searching for the first index value in a sparsely populated index. The use case for the FIRST function is to determine definitively where you should start when navigating a collection.

# LAST Method

The LAST method is a function. Like the FIRST function, the LAST function returns the index of a boundary element of the collection. The LAST function returns the highest index value used in a collection. The LAST function also returns the same value as the COUNT value in varray and table collections, which isn't always the same value returned by the LIMIT function. While LAST function returns the highest integer value from varray and table collections, it returns either the highest integer value or the highest string index value from an associative array. Oracle Database uses the NLS_COMP and NLS_SORT values to create alphabetical sorting rules, which decide how to sort strings.

If you replace the FIRST function call with a LAST function call on line 15 from the sample program for the FIRST method (presented in the previous section), the program prints the highest alphabetical string index and value:

```
14    dbms_output.put_line(
15       'Index ['||lv_table.LAST||'] ['||x_list (lv_table.LAST)||']');
```

And, that is,

![](bbox=[0.106, 0.601, 0.326, 0.618])

The LAST function is critical in finding the last index value in any collection, but its [referring to LAST] indeed of FIRST] importance becomes most evident when searching for the last index value in an associative array and a sparsely populated string index.

# LIMIT Method

The LIMIT method is a function. It returns the highest possible subscript value for a varray, and you can't use it with any other type of collection.

The example program that follows illustrates the LIMIT method:

![](bbox=[0.106, 0.804, 0.293, 0.821])

```
2   /* Define an associative array. */
3   TYPE x_varray IS VARRAY(5) OF INTEGER;
4
5   /* Declare an initialized table collection. */
6   lv_varray  X_VARRAY := x_varray(1,2,3);
7
8   BEGIN
9   /* Print the count and limit values. */
```