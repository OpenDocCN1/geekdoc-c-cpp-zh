# INVERSES OF MATRICES WITH A SPREADSHEET

# EXAMPLE 19.21

Use a spreadsheet to find the inverse of \( B = \begin{bmatrix} 8 & 4 \\ 3 & 2 \end{bmatrix} \).

SOLUTION Enter matrix B in Cells C1 through D2 as shown in Figure 19.2a. In order to display each cell of the inverse matrix, Excel requires two functions. The MINVERSE function returns the inverse matrix as an array of numbers. The INDEX function returns the contents of the cell defined by rows and columns. In Cell C4, enter =INDEX(MINVERSE(C1:D2), 1, 1). The C1:D2 portion of the formula identifies the matrix B in Cells C1 through D2. The 1, 1 portion of the formula identifies the ROW and COLUMN of the cell in the inverse matrix we want to write in this cell. (See Figure 19.2b.) In Cell D4, enter =INDEX(MINVERSE(C1:D2), 1, 2). (See Figure 19.2c.) The 1, 2 portion of the formula identifies the first row and second column as the cell in the inverse we wish to write. The process is repeated for the other two cells (see Figures 19.2d and 19.2e.) To convert all the entries to fractions, select the array and, under Format, select Cells. Select the Number tab and select Fraction to convert the decimal representations to fractions. The result is shown in Figure 19.2f.

![](bbox=[0.102, 0.533, 0.332, 0.626])

![](bbox=[0.382, 0.5, 0.626, 0.626])

![](bbox=[0.692, 0.5, 0.936, 0.626])

![](bbox=[0.102, 0.653, 0.332, 0.786])

![](bbox=[0.382, 0.653, 0.626, 0.786])

![](bbox=[0.692, 0.723, 0.792, 0.786])

# EXERCISE SET 19.3

In Exercises 1–20, if the given matrix is invertible, find its inverse.

+   1. \(\begin{bmatrix} 6 & 1 \\ 5 & 1 \end{bmatrix}\)
+   2. \(\begin{bmatrix} 5 & 1 \\ 9 & 2 \end{bmatrix}\)
+   3. \(\begin{bmatrix} 10 & 4 \\ 8 & 3 \end{bmatrix}\)
+   4. \(\begin{bmatrix} 9 & 6 \\ 4 & 3 \end{bmatrix}\)