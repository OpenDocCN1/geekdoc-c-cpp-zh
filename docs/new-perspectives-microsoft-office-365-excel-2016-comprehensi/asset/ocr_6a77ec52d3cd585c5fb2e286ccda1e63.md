# Figure 6-17 Total rental income for Child Care Centers from Petosky, Flint, and Jackson in Quarter 1

![](bbox=[0.05, 0.14, 0.88, 0.47])

Trouble? If 44263 doesn't appear in cell B6 in the Summary worksheet in the Urban Centers 2017 workbook, you might have clicked an incorrect cell for an external reference in the formula. Repeat Steps 1 through 6 to correct the formula.

You'll use the same process to enter the external reference formula for cells C6, D6, and E6, which contain the total rental income for Child Care Centers in Quarter 2, Quarter 3, and Quarter 4, respectively. These formulas will calculate the total amounts from all three locations.

# To create the remaining external reference formulas:

+   1. In the Urban Centers 2017 workbook, in the Summary worksheet, select cell C6, and then type = to begin the formula.
+   2. Click the Petosky workbook, click cell C6 in the Summary worksheet, and then type +. The formula in the Urban Centers 2017 workbook includes the external reference to cell C6 in the Summary worksheet in the Petosky workbook.
+   3. Click the Flint workbook, click cell C6 in the Summary worksheet, and then type +. The formula includes an external reference to cell C6 in the Summary worksheet in the Flint workbook.
+   4. Click the Jackson workbook, click cell C6 in the Summary worksheet, and then press the Enter key. The external reference formula is complete.
+   5. In the Urban Centers 2017 workbook, in the Summary worksheet, click cell C6. Cell C6 displays 44896—the total rental income for Child Care Centers in Quarter 2 in Petosky, Flint, and Jackson, respectively. The formula in the formula bar: =[Petosky.xlsx]Summary!$C$6+[Flint.xlsx]Summary!$C$6+[Jackson.xlsx]Summary!$C$6.