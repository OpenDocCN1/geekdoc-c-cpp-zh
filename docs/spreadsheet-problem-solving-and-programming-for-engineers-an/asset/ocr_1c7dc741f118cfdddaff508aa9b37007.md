The first two arguments are as before, and the match_type argument is given by

+   1 Finds the largest value in the lookup range that is ≤ the lookup value. Values in the lookup range must be in ascending/alphabetical order. This is the default if match type is left out.
+   0 Finds an exact match or returns an error. Just as with the VLOOKUP and HLOOKUP functions, items in the lookup range can be in any order.
+   -1 Finds the smallest value in the lookup range that is ≥ the lookup value. Values in the lookup range must be in descending/reverse-alphabetical order.

Figure 4.35 illustrates how the MATCH function can be used with our previous example. This uses the 0 value for the match type to require an exact match. The Nominal value of 3 is located at the 9th position in the Nom range.

How come we use the result of the MATCH function? That is where the INDEX function comes in. The syntax of the INDEX function is

```
INDEX(table_range,row_number,column_number)
```

![](bbox=[0.26, 0.43, 0.73, 0.86])