# Figure 3.5: PROC REPORT using the SPANROWS option

| Sex | Name | Age | Height | Weight |
|---|---|---|---|---|
| F | Alice | 13 | 56.5 | 84 |
| | Barbara | 13 | 65.3 | 98 |
| | Carol | 14 | 62.8 | 102.5 |
| | Jane | 12 | 59.8 | 84.5 |
| | Janet | 15 | 62.5 | 112.5 |
| M | Alfred | 14 | 69 | 112.5 |
| | Henry | 14 | 63.5 | 102.5 |
| | James | 12 | 57.3 | 83 |

# Preventing Cell Merging in PROC TABULATE

By default when PROC TABULATE has a class variable header on the left side of the table, it creates an additional row in the table that must be spanned by the first row data cells. This addition causes the first row data cells to be larger than those in the rest of the table. In many destinations, it also puts the actual data values effectively in the first data row with a blank data row below it (although it doesn’t appear this way visually because the renderer spans the cells and aligns the data value at the bottom).

One destination where this is particularly problematic is ExcelXP. Because the data values go into the first row, it can cause problems with formulas that reference cells. To work around this issue, PROC TABULATE has an option called NOCELLMERGE. This option causes the data cells in the first row to be blank and the data values to go into the second row without any row spanning effect.

Here is an example that uses the NOCELLMERGE option. The data cells are colored red to show that they no longer span the first two rows.

```
PROC TABULATE DATA=sashelp.class;
CLASS sex age;
TABLE sex*{style={backgroundcolor=red}} all, age
/ NOCELLMERGE;
RUN;
```

Figure 3.6 shows the output from this code.

# Figure 3.6: PROC TABULATE using the NOCELLMERGE option