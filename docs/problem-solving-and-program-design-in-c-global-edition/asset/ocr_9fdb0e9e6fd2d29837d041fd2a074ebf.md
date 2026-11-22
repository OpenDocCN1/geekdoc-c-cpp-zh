```
return (status);
*/
/*
* Stores value in all elements of revenue.
* Pre: value is defined and num_rows is the number of rows in
* revenue.
* Post: All elements of revenue have the desired value.
*/
void
initialize(double revenue[][NUM_QUARTERS], /* output */
int num_rows, /* input */
double value) /* input */
{
int row;
quarter_t quarter;

for (row = 0; row < num_rows; ++row)
for (quarter = summer; quarter <= spring; ++quarter)
revenue[row][quarter] = value;
}
```

# Coding Functions sum_rows and sum_columns

The design and implementation of functions sum_rows and sum_columns are left as an exercise for you. Function sum_rows will need nested loops similar to those in function initialize. Full execution of the inner loop should add up the values in one row of sales. After exiting the inner loop, the accumulated sum should be stored in the element of sum_rows corresponding to the current row. Function sum_columns will need a revision of the nested loops that allows the column subscript to remain constant while the row subscript varies.

# Coding Function display_table

You should display the information in a two-dimensional array in the same way that humans visualize it: as a table whose rows correspond to the array’s first dimension and whose columns correspond to the array’s second dimension. To accomplish this, access and display the array elements row by row.

Function display_table (Fig. 7.26) displays the data in the revenue table in the form shown in Fig. 7.23. Since the display represents thousands of dollars, the values must be divided by 1000 and rounded, the purpose of helper function whole_thousands, whose code is also shown in Fig. 7.26. In addition to the array