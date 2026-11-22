You can type Eq. (E15.4.3) into cell B21 so that it gets its time value from cell B20 and the other parameter values from cells elsewhere on the sheet (see below for how we set up the whole sheet). Then go to cell B20 and point its value to cell B21.

Once you enter these formulations, you will immediately get the error message: “Cannot resolve circular references” because B20 depends on B21 and vice versa. Now, go to the Tools/Options selections from the menu and select calculation. From the calculation dialogue box, check off “iteration” and hit “OK.” Immediately the spreadsheet will iterate these cells and the result will come out as

| | A | B |
|---|---|---|
| 19 | Root location: | |
| 20 | t | 10.2551 |
| 21 | f(t) | 10.25595 |

Thus, the cells will converge on the root. If you want to make it more precise, just strike the F9 key to make it iterate some more (the default is 100 iterations, which you can change if you wish).

An Excel worksheet to calculate the pertinent values can then be set up as shown in Fig. 15.6. The unshaded cells are those containing numeric and labeling data. The shaded

# FIGURE 15.6 Excel spreadsheet set up for the nonlinear parachute optimization problem.

| | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| 1 | Parachute Optimization Problem | | | | | | |
| 2 | | | | | | | |
| 3 | Parameters: | | | Design variables: | | | |
| 4 | Mt | | | r | 1 | | |
| 5 | 2000 | | | | | | |
| 6 | g | | | n | 1 | | |
| 7 | cost1 | | | Constraints: | | | |
| 8 | cost2 | | | 56 | | | |
| 9 | cost3 | | | 0.1 | variable | type | limit |
| 10 | vc | 20 | | y | 95.8786 | <= | 20 |
| 11 | kc | 3 | | n | 1 | >= | 1 |
| 12 | x0 | 500 | | | | | |
| 13 | Calculated values: | | | Objective function: | | | |
| 14 | A | 6.283185 | | Cost | 283.1438 | | |
| 15 | I | 1.414214 | | | | | |
| 16 | c | 18.84956 | | | | | |
| 17 | m | 2000 | | | | | |
| 18 | Root Location: | | | | | | |
| 19 | t | 10.26439 | | | | | |
| 20 | f(t) | 10.26439 | | | | | |