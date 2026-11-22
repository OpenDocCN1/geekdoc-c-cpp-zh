# FIGURE 16.5 Excel spreadsheet set up to evaluate the cost of waste treatment on a regulated river system. Column F contains the calculation of concentration according to Eq. (16.6). Cells F4 and H4 are highlighted to show the formulas used to calculate c1 and treatment cost for city 1. In addition, highlighted cell H9 shows the formula [Eq. 16.8] for total cost that is to be minimized.

| | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| 1 | \multicolumn{8}{c}{Least-Cost Treatment of Wastewater} |
| 2 | City | Untreated | Treatment x | Discharge W | Unit cost d | River conc. | WQ standard | Treatment cost |
| 3 | | | | | | | | |
| 4 | 1 | 1.00E+09 | 0 | 1.00E+09 | 2.00E-06 | 100.00 | 20.00 | 0.00 |
| 5 | 2 | 2.00E+09 | 0 | 2.00E+09 | 2.00E-06 | 40.00 | 20.00 | 0.00 |
| 6 | 3 | 4.00E+09 | 0 | 4.00E+09 | 4.00E-06 | 47.27 | 20.00 | 0.00 |
| 7 | 4 | 2.50E+09 | 0 | 2.50E+09 | 4.00E-06 | 22.48 | 20.00 | 0.00 |
| 8 | Segment | River flow | removal | | | | Total | 0.00 |
| 9 | 1-3 | 1.00E+07 | 0.5 | | | | | |
| 10 | 2-3 | 5.00E+07 | 0.35 | | | | | |
| 11 | 1-2 | 1.10E+08 | 0.6 | | | | | |
| 12 | 3-4.5 | 2.50E+08 | | | | | | |
| 13 | | | | | | | | |
| 14 | | | | =D4/B10 | =$B$4*$C$4*$E$4 | =SUM(H4:H7) | | |

Thus, the objective function is to minimize treatment cost [Eq. (16.8)] subject to the constraint that water-quality standards must be met for all parts of the system [Eq. (16.9)]. In addition, treatment cannot be negative or greater than 100% removal [Eq. (16.10)]. The problem can be solved using a variety of packages. For the present application, we use the Excel spreadsheet. As seen in Fig. 16.5, the data along with the concentration calculations can be set up nicely in the spreadsheet cells. Once a spreadsheet is created, the selection Solver is chosen from the Tools menu. At this point a dialogue box will be displayed, querying you for pertinent information. The pertinent cells of the Solver dialogue box would be filled out as

![](bbox=[0.32, 0.58, 0.96, 0.86])

Notice that not all the constraints are shown, because the dialogue box displays only six constraints at a time.