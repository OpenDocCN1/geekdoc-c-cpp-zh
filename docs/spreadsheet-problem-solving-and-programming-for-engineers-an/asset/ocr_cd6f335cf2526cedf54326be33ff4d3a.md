# 4.2 DETERMINING RANKS OF TABLE ENTRIES

The rank of a number is its position relative to other values in a list. For example, if you sorted a list of numbers, the rank of a number would be its position. Rather than sorting a range of cells or tables, we would prefer in certain applications just to know the ranks of the items either by columns or rows. Excel provides a RANK function to accomplish this, which has the general syntax:

```
RANK(number, ref, order))
```

where number (required) = the number whose rank you want to find, ref (required) = an array of, or a reference to, a list of numbers, and order (optional) = a number specifying how to rank the number. If order is 0 (zero) or omitted, Excel ranks number as if ref was a list sorted in descending order. If order is any nonzero value, it ranks number as if the list was sorted in ascending order.

A simple application of the function for a block of random numbers is illustrated in Figure 4.11. The first argument of the RANK function points to a cell in the table, and the second argument provides the cell address of the table as an absolute reference. The latter is because we don't anticipate moving the location of the table and may copy the formula. The result is 8, which indicates that 62.2 is 8th value in the table ranked from maximum to minimum.

Using a similar formula to that in Figure 4.11, we can create a mirror block of ranks for the entire table. This is shown in Figure 4.12. In this case, because the RANK formula is copied, the referenced range of cells must be either absolute or named.

Returning to our bed materials table, as shown, for example, in Figure 4.2, we can create a mirror block of ranks where each column is ranked individually.

| | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | |
| 2 | | | | | | | | |
| 3 | | 87.6 | 34.9 | 47.9 | 42.2 | | | |
| 4 | | 15.1 | 12.7 | 69.5 | 4.4 | | | |
| 5 | | 72.5 | 32.3 | 62.2 | 91.0 | | | |
| 6 | | 59.0 | 11.3 | 76.6 | 91.7 | | | |
| 7 | | 32.0 | 47.6 | 60.1 | 89.9 | | | |
| 8 | | 12.9 | 12.7 | 40.1 | 28.0 | | | |

FIGURE 4.11 Use of the RANK function with a block of random numbers.

| A | B | C | D | | | | | |
|---|---|---|---|---|---|---|---|---|
| 87.6 | 34.9 | 47.9 | 42.2 | | 4 | 15 | 11 | 13 |
| 15.1 | 12.7 | 69.5 | 4.4 | | 19 | 21 | 7 | 24 |
| 72.5 | 32.3 | 62.2 | 91.0 | | 10 | 16 | 8 | 3 |
| 59.0 | 11.3 | 76.6 | 91.7 | | 4 | 23 | 5 | 1 |
| 32.0 | 47.6 | 60.1 | 89.9 | | 17 | 12 | 9 | 3 |
| 12.9 | 12.7 | 40.1 | 28.0 | | 20 | 21 | 14 | 18 |

FIGURE 4.12 Creating a mirror block of ranks.