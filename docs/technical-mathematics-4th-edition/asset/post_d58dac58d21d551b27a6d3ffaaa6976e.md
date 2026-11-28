
## GRAPHS OF y = A sin(Bx + C) + D AND y = A cos(Bx + C) + D

Graphing, we get the following summary box. It includes everything we have discussed in the last two sections, so this one box can replace all of the other boxes in these two sections.

A curve of the form y = A sin(Bx + C) + D or y = A cos(Bx + C) + D has

| Amplitude | Period | Frequency | Horizontal displacement | Vertical displacement | If measured in |
|---|---|---|---|---|---|
| \|A\| | 2π/\|B\| | \|B\|/2π | -C/B | D | radians |
| \|A\| | 360°/\|B\| | \|B\|/360° | -C/B | D | degrees |

If the horizontal displacement is negative, the entire curve will be shifted to the left. When the horizontal displacement is positive, the entire curve will be shifted to the right. The horizontal displacement gives you the x-coordinate at which to begin drawing one period of y = A sin(Bx + C) + D or y = A cos(Bx + C) + D. If A < 0, the graph is "flipped" over the line y = D.

### EXAMPLE 10.14

Sketch one cycle of the graph of y = -1/2 sin(-4x + π) - 3.

### SOLUTION

Here A = -1/2, B = -4, C = π, and D = -3. The function has an amplitude of |-1/2| = 1/2 and a period of 2π / |-4| = π/2. Since C = π, the horizontal shift is -C/B = -π/(-4) = π/4. We begin sketching the curve at x = π/4. The period of π/2 indicates that one complete cycle will end at x = π/4 + π/2 = 3π/4. The zeros of y = -1/2 sin(-4x + π) will occur when x = π/4 and x = 3π/4, and midway between these two points at x = π/2. The maximum value is at x = 3π/8 and the minimum value is at x = 5π/8. The vertical displacement is -3, which means that the graph will be shifted 3 units downward. The graph of y = -1/2 sin(-4x + π) - 3 is shown in Figure 10.16.

![](img/dc317dd5d49b1e251f8b6236a66beb18_523_0.png)

Figure 10.16

## MODELING PERIODIC FUNCTIONS

In previous chapters we have seen how to use a calculator and spreadsheet to produce linear and quadratic regression equations. In this section we will use a calculator and spreadsheet to produce sinusoidal regression equations.

### EXAMPLE 10.15

The data in Table 10.1 give the number of hours between sunrise and sunset in Seattle, Washington, on the 1st and 16th of each month for 2010.

| Month | Date | Hours |
|---|---|---|
| January | 1 | 8.52 |
| January | 16 | 8.92 |
| February | 1 | 9.58 |
| February | 16 | 10.35 |
| March | 1 | 11.07 |
| March | 16 | 11.93 |
| April | 1 | 12.85 |
| April | 16 | 13.68 |
| May | 1 | 14.48 |
| May | 16 | 15.18 |
| June | 1 | 15.72 |
| June | 16 | 15.97 |
| July | 1 | 15.92 |
| July | 16 | 15.57 |
| August | 1 | 14.95 |
| August | 16 | 14.23 |
| September | 1 | 13.37 |
| September | 16 | 12.52 |
| October | 1 | 11.68 |
| October | 16 | 10.82 |
| November | 1 | 9.97 |
| November | 16 | 9.27 |
| December | 1 | 8.27 |
| December | 16 | 8.43 |

Source: http://aa.usno.navy.mil/

Determine a sinusoidal regression for this data.

### SOLUTION

Before we enter the data in a calculator we need to decide on a numbering system for the x-axis. One system would be to let January 1 = 1, January 16 = 16, February 1 = 32, February 28 = 59, ... December 31 = 365. Using this procedure we get the data in Table 10.2.

| Month | Date | Day | Hours |
|---|---|---|---|
| January | 1 | 1 | 8.52 |
| January | 16 | 16 | 8.92 |
| February | 1 | 32 | 9.58 |
| February | 16 | 47 | 10.35 |
| March | 1 | 60 | 11.07 |
| March | 16 | 76 | 11.93 |
| April | 1 | 91 | 12.85 |
| April | 16 | 106 | 13.68 |
| May | 1 | 121 | 14.48 |
| May | 16 | 136 | 15.18 |
| June | 1 | 152 | 15.72 |
| June | 16 | 167 | 15.97 |
| July | 1 | 182 | 15.92 |
| July | 16 | 197 | 15.57 |
| August | 1 | 213 | 14.95 |
| August | 16 | 228 | 14.23 |
| September | 1 | 244 | 13.37 |
| September | 16 | 259 | 12.52 |
| October | 1 | 274 | 11.68 |
| October | 16 | 289 | 10.82 |
| November | 1 | 305 | 9.97 |
| November | 16 | 319 | 9.27 |
| December | 1 | 335 | 8.27 |
| December | 16 | 350 | 8.43 |

![](img/dc317dd5d49b1e251f8b6236a66beb18_524_0.png)

Figure 10.17a

### Using a Calculator

The data is entered into a calculator using the same procedures we have used before. A graph of the data is in Figure 10.17a.

To determine the sinusoidal regression curve we first make sure the calculator is in radian mode. Then press STAT [CALC]. The cursor should now be on the line C:SinReg. As before, if you add the name of the list with the x-values 2ND [L1], the list with the y-values 2ND [L2], VARS [ > ] 1. After you get the regression values press GRAPH to get the result in Figure 10.17b.

### EXAMPLE 10.15 (Cont.)

As we see, the regression equation for this data is y ≈ 3.7768 sin(0.01652t − 1.2682) + 12.0707 hours of daylight on day t of 2010.

![](img/dc317dd5d49b1e251f8b6236a66beb18_525_0.png)

Figure 10.17b

### Using a Spreadsheet

The data is entered into the spreadsheet in the same format as the table. The data is graphed in the same way as earlier scatter plots with the result shown in Figure 10.17c.

Unlike many other functions, Excel does not have a built-in modeling tool for sine functions. However, a model can be found using SOLVER.

The model we will attempt to find is in the form y = a sin(bx + c) + d where a, b, c, and d are constants.

Construct a template similar to the one shown in Figure 10.17d. Column A and Column B should contain the points from the given information. Column C will contain the model using the four constants in cells D4, E4, F4, and G4: “=D$4*SIN($E$4*A4+$F$4) + $G$4.” Column H will be the squared error between the y-value in Column B and the model in Column C: “=(B4 - C4)^2.” Column I will contain the sum of the squared errors: “=SUM(H4:H27).” (Note: it is helpful to have something in Cells D4, E4, F4, and G4.)

The idea is to make the “Sum of the Squared Errors” the very smallest number possible. You can experiment with different values for a, b, c, and d to see what happens to that sum.

Now, use Solver. Place the cursor on cell I4. We want to minimize the value in I4 by changing the values in D4, E4, F4, and G4 (see Figure 10.17f). Solver can produce errors if the values that are going to change are too far from the solution you desire. In this case, the data is sinusoidal with a period of 360 and an amplitude of about 4.5. The curve is shifted vertically by about 12. So, 2π/b = 360 which means b ≈ .0175.

![](img/dc317dd5d49b1e251f8b6236a66beb18_525_1.png)

Figure 10.17c

1 On recent versions of Microsoft Excel, Solver is an add-in program that is available when you install Microsoft Office or Excel. To use it in Excel, however, you need to load it first. Directions for loading the Solver add-in are in Excel help.

After several attempts, with different combinations of values for a, b, c, and d, Solver finds that an appropriate model (see Figure 10.17g) with the graph in Figure 10.17h. (A model is “appropriate” if the scatter plot of the data and the model-data is about the same.)

| | A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | |
| 2 | Day | Hours | Model: y= | A | B | C | D | Squared Errors | Sum of Squared Errors |
| 3 | 3 | 8.52 | 12.9092974 | 1 | 2 | 0 | 12 | 19.2659319 | 196.818266 |
| 4 | 4 | 16 | 8.92 | 12.5514267 | | | | 13.1872597 | 177.5523341 |

Figure 10.17d

| | A | B | C | D | E | F | G | H | J | K |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | |
| 2 | Day | Hours | Model: y= | A | B | C | D | | | |
| 3 | 1 | 8.52 | 12.926373 | 4 | 0.0175 | 0.04 | 12.13 | 14.7676751 | | |
| 4 | 5 | 16 | 8.92 | 13.912660 | | | | | | |
| 5 | 6 | 32 | 9.58 | 14.889172 | | | | | | |
| 6 | 7 | 44 | 10.35 | 15.0301489 | | | | | | |
| 7 | 8 | 60 | 11.07 | 15.0769707 | | | | | | |
| 8 | 9 | 76 | 11.56 | 15.000277 | | | | | | |
| 9 | 10 | 91 | 11.85 | 16.1235877 | | | | | | |
| 10 | 11 | 107 | 12.13 | | | | | | | |
| 11 | 12 | 121 | 12.35 | | | | | | | |
| 12 | 13 | 128 | 12.48 | | | | | | | |
| 13 | 14 | 136 | 12.54 | | | | | | | |
| 14 | | | | | | | | | | |
| 15 | 147 | 10.67 | | | | | | | | |

Figure 10.17e

| | A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | |
| 2 | Day | Hours | Model: y= | A | B | C | D | Squared Errors | Sum of Squared Errors |
| 3 | 1 | 8.52 | 8.48436113 | 3.7755 | 0.0165 | -1.264 | 12.064 | 0.00127013 | 0.365817733 |
| 4 | 5 | 16 | 8.92 | 8.88736067 | | | | 0.00106533 | |
| 5 | 6 | 32 | 9.58 | 9.526086992 | | | | 0.00253141 | |

Figure 10.17f

| | A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | |
| 2 | Day | Hours | Model: y= | A | B | C | D | Squared Errors | Sum of Squared Errors |
| 3 | 1 | 8.52 | 8.48436113 | 3.7755 | 0.0165 | -1.264 | 12.064 | 0.00127013 | 0.365817733 |
| 4 | 5 | 16 | 8.92 | 8.88736067 | | | | 0.00106533 | |
| 5 | 6 | 32 | 9.58 | 9.526086992 | | | | 0.00253141 | |

Figure 10.17g

![](img/dc317dd5d49b1e251f8b6236a66beb18_526_0.png)

Figure 10.17h
