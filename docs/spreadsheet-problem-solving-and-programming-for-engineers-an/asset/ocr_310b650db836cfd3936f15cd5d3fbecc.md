Based on the prototype, we create a user-defined function in a VBA module associated with the workbook.

```
Function MAD(data_array)
Dim med_array()
n = data_array.Count
ReDim med_array(n)
data_median = _
Application.WorksheetFunction.Median(data_array)
For i = 1 To n
med_array(i) = Abs(data_array(i) - data_median)
Next i
MAD = _
Application.WorksheetFunction.Median(med_array) / 0.6745
End Function
```

As our prototype shows, VBA needs to create an array for the absolute deviations from the median. An issue in creating the code is that we do not know the size of the data_array argument. The technique used to accomplish this is to create an empty array, med_array, using the Dim statement, determine the number of data in data_array using its Count property, and then expand the empty med_array to the appropriate size using the ReDim statement.

The median of the input argument data_array is computed by borrowing the Median function from the spreadsheet environment. Next, we introduce a For loop that fills the med_array with the absolute values of the differences between the data_array elements and their median. The index of the For loop is i, and that is used as the subscript (or index) of the respective arrays. We will see more about For loops in Chapter 11. Finally, the function name, MAD, is assigned the median of med_array, again borrowing the Median function divided by 0.6745.

The implementation of the MAD function is illustrated in Figure 10.9. We can use the on-sheet prototype calculation to validate the user-defined function. Our MAD function will also compute a result for a rectangular block of cells. This is shown in Figure 10.10. The spreadsheet in the figure contrasts the built-in sample standard deviation function, STDEV.S, with our user-defined MAD function.

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | median =MEDIAN(D2:D6) | | data | | absolute deviations | |
| 2 | 2 | median -MEDIAN(D2:D6) | 14.71 | =ABS(D2-$E$2) | 3.79 | |
| 3 | 3 | | 10.43 | =ABS(D3-$E$2) | 3.79 | |
| 4 | MAD =MEDIAN(E2:E6) | | 10.73 | =ABS(D4-$E$2) | 0.51 | |
| 5 | 4 | | 10.05 | =ABS(D5-$E$2) | 5.82 | |
| 6 | MAD fn =MAD(D2:D6) | | 10.51 | =ABS(D6-$E$2) | 5.82 | |

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | median | 10.53 | data | | absolute deviations | |
| 2 | 2 | MAD =MEDIAN(E2:E6) | 10.19 | 10.93 | 0.8 | |
| 3 | 3 | 4 | MAD fn = 1.19 | 10.19 | 10.93 | 0.8 |
| 4 | 5 | MAD fn = 1.19 | 10.05 | | 0.88 | |
| 5 | 6 | | 10.51 | | 0.42 | |

FIGURE 10.9 Implementation of the user-defined MAD function.