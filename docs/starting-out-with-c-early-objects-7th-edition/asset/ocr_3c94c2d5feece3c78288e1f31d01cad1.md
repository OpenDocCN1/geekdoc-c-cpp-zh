In either case, the values are assigned to hours in the following manner:
hours[0][0] is set to 0
hours[0][1] is set to 1
hours[0][2] is set to 2
hours[1][0] is set to 3
hours[1][1] is set to 4
hours[1][2] is set to 5

Figure 8-15 Illustrates the initialization.

# Figure 8-15

| | Column 0 | Column 1 |
|---|---|---|
| Row 0 | 8 | 5 |
| Row 1 | 7 | 9 |
| Row 2 | 8 | 3 |

The extra braces that enclose each row's initialization list are optional. Both of the following statements perform the same initialization:

```
int hours[2][2] = { { 10, 5 }, { 7, 9 } };
int hours[2][2] = { 10, 5, 7, 9 };
```

Because the extra braces visually separate each row, however, it's a good idea to use them. In addition, the braces give you the ability to leave out initializers within a row without omitting the initializers for the rows that follow it. For instance, look at the following array declaration:

```
int table[3][2] = { { 3, 4 }, { 1 }, { 5 } };
```

table[0][0] is initialized to 1, table[1][0] is initialized to 3, table[1][1] is initialized to 4, and table[2][0] is initialized to 5. The uninitialized elements (in this case table[0][1] and table[2][1]) are automatically set to zero.

# Passing Two-Dimensional Arrays to Functions