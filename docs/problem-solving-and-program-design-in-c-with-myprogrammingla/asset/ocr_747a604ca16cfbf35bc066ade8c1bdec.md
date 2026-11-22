# Coding Function scan_table

Function scan_table (Fig. 7.25) scans in the data from the file revenue.txt one line at a time until end of file or an error is encountered. The unit and quarter values are input as int data, since types unit_t and quarter_t are strictly for the internal use of the program. Because C represents enumeration types as integers, an array with enumeration type subscripts can be accessed using either an enumeration type subscript or the associated integers. Within the loop body, scan_table checks the range of both the unit and the quarter of the current transaction. If the data are valid, the statement

```
revenue[trans_unit][quarter] += trans_revenue;
```

adds the current revenue amount to the total being accumulated for the unit indicated by trans_unit (row subscript) and quarter (column subscript). Because the data are in no particular order, the elements of array revenue are accessed randomly. Before beginning the data scan, the function must initialize all the elements of the revenue array to zero. This is the purpose of the call to initialize. The implementation of function initialize is also shown in Fig. 7.25. Because initialize must change the value of every element of revenue, it accesses the elements sequentially, using nested for loops. The outer for loop provides row subscripts of type unit_t running from emer to psch, and the inner loop provides column subscripts of type quarter_t running from summer through spring.

# FIGURE 7.25 Function scan_table and Helper Function Initialize

```
/*
 * Scans the revenue data from REVENUE_FILE and computes and stores the
 * revenue results in the revenue table. Flags out-of-range data and data
 * format errors.
 *
 * Post: Each entry of revenue represents the revenue total for a
 *       particular unit and quarter.
 *
 * Returns 1 for successful table scan, 0 for error in scan.
 *
 * Calls: initialize to initialize table to all zeros
 */
int
scan_table(double revenue[][NUM_QUARTERS], /* output */
           int num_rows)                   /* input */
{
    double trans_amt;      /* transaction amount */
    int trans_unit;        /* unit number */
    int quarter;           /* revenue quarter */
    FILE *revenue_filep;   /* file pointer to revenue file */
    int valid_table = 1;   /* data valid so far */
```