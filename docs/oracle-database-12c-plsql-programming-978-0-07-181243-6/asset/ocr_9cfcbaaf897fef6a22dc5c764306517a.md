Line 5 declares a local lv_array table collection with a single null element value. Line 8 checks whether there's memory allocated for the first element of the collection, and it returns true and prints

```
Valid collection.
```

That's why you should combine it with an evaluation that checks whether the element contains a value. You can modify line 8 like this to check for memory allocation and a value:

```
8 IF lv_array.EXISTS(1) AND lv_array(1) IS NOT NULL THEN
```

The conjunction operator (AND) guarantees that when the EXISTS function returns false, the comparison operation stops. Conjunctive operators perform short-circuit evaluation, and they pare the evaluation tree when one comparison is false. A short-circuit evaluation guarantees that the second condition is never reached when the first is false.

There are five standard collection exceptions, described in Table 6-4.

The following subsections examine each of the Collection API methods in alphabetical order, with examples to demonstrate each of the methods in action. Some examples include multiple Collection API methods because, like the coverage of the collection types, it is hard to treat the Collection API methods in isolation. Where a single example fully covers multiple methods, it will be cross referenced.

# COUNT Method

The COUNT method is a function. It has no formal parameter list. It returns the number of elements in the array. The number of elements in an array corresponds to the closing boundary element of a collection because Oracle Database uses 1-based index numbering. The following example program returns the number of items in a collection by using the COUNT method.

```
SQL> DECLARE
2 /* Define a table collection. */
3 TYPE x_table IS TABLE OF INTEGER;
```

| Collection Exception | Raised By |
|---|---|
| COLLECTION_IS_NULL | An attempt to use a null collection. |
| NO_DATA_FOUND | An attempt to use a subscript that has been deleted or is nonexistent in an associative array. |
| SUBSCRIPT_BEYOND_COUNT | An attempt to use a numeric index value that is higher than the current maximum number value or an element that has been deleted from a table. The error applies only to varray and table collections. |
| SUBSCRIPT_OUTSIDE_LIMIT | An attempt to use a numeric index value outside of the LIMIT return value. The error applies only to a varray collection. |
| VALUE_ERROR | An attempt is made to use a data type that cannot be converted to a PLS_INTEGER type. |