
The first equation to graph will be of a straight line, y = 2x + 7. Before we begin to graph this function, or any function, we must determine the domain of this function and what portion we want to see. The viewing range of this function is partially determined by the allowable values of y that can appear on the calculator's screen.

## EXAMPLE 4.62

Use a spreadsheet to sketch the graph of f(x) = 2x + 7.

SOLUTION We will need two columns. We will use Column A for the x-values and Column B for the values of the function. Enter x in Cell A1 and enter f(x) in Cell B1. (See Figure 4.37a.) Notice the row above the column headings. In the left cell it shows B1, because you have clicked on Cell B1. To the right of that cell is an equal sign and a cell with f(x) displayed. This cell, which we will call the “Formula Bar,” shows what is entered in Cell B1. In this case, f(x).

Next, enter appropriate values in Column A beginning in Cell A2. If you wish to examine the behavior of the function in the interval between -5 and 4, then enter values between -5 and 4. The more values you enter, the more accurate your graph will be. (For right now, enter each number one by one in each cell. Later, we will find shortcuts for this tedious process.) (See Figure 4.37b.)

After entering the x-values, we now will calculate the values of the function. Move to Cell B2. (Place the mouse on Cell B2 and left click, or use the arrows to move to the highlighted cell.) To enter a formula in Cell B2, start with an equal sign and then type the remainder of the function, the part on the right-hand side of the equal sign. However, we want the value of the function displayed in Cell B2 to use the value of x in the cell immediately to the left, A2. So instead of using x in the formula we will use A2 as the variable. Enter =2*A2+7 in Cell B2. (See Figure 4.37c.)

It is important to understand that the value in Cell B2 is calculated using the value of x in Cell A2. Another way to explain this is that the value of Cell B2 is calculated using the value of x in the cell just to the left of it. This is called relative position—an important concept in spreadsheets. The formula that you want to have in Cell B3 is =2*A3+7, in B4 we want =2*A4+7, and so on. However we do not want to type all of these functions. There is an easier way. It can be done very easily by copying instead of going to each cell and typing the appropriate formula.

![](img/dc317dd5d49b1e251f8b6236a66beb18_251_0.png)

| A | B | C | D |
|---|---|---|---|
| x | f(x) | | |
| -5 | | | |
| -4 | | | |
| -3 | | | |
| -2 | | | |
| -1 | | | |
| 0 | | | |
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

![](img/dc317dd5d49b1e251f8b6236a66beb18_252_0.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_252_1.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_252_2.png)

Place the cursor on the bottom right corner of Cell B2. (See Figure 4.37d.) As you move the cursor to that position, it changes shape. When you see the cursor change shape to a cross, press and hold the left mouse button down and drag the cursor down Column B through Row 11 (the extent of the x-values). When you release the mouse the formula in Cell B2 will have been copied down the page.

Figure 4.37e shows the first step after you click and drag the mouse down Column B. When you release the mouse, your spreadsheet should look like what appears in Figure 4.37f.

Examine the formulas in Column B. As the formulas were copied, the formulas changed so that the value used in the formula was also in the cell immediately to the left of the formula. In every case the calculation is 2 times the value in cell immediately to the left plus 7. You can see this by clicking on one of the cells in column B. For example, if you click on cell B4 you will see =2*A4+7 in the Formula Bar.

![](img/dc317dd5d49b1e251f8b6236a66beb18_252_3.png)

We now have a limited table of values for the function f(x) = 2x + 7. To graph the function, we need to highlight the table we just constructed. Left click on Cell A1 and hold the left mouse key down as you move the cursor to Cell B11. As you move the cursor, the cells should become highlighted. (See Figure 4.37g.)

![](img/dc317dd5d49b1e251f8b6236a66beb18_252_4.png)

Release the mouse key (leaving the cells highlighted) and move the cursor up to “Chart Wizard”. Locating Chart Wizard will depend on the version of Excel that you are using. On some versions it will appear as a small icon on the top standard menu. In the version used for this text, it appears on one of the toolbars on the worksheet, as shown in Figure 4.37h. If this does not work, then look on the Insert menu and click on “Chart . . .”

Click on Chart Wizard to begin the process of constructing a graph of the function. The first step (see Figure 4.37i), is to select the type of graph. Choose XY (Scatter) at the far right, as shown in Figure 4.37i, and choose the sub-type that places a smooth line between the data points (see Figure 4.37i).

Please note that we did not choose the chart type “Line” because this chart type will not always space the points on the x-axis correctly.

## EXAMPLE 4.62 (Cont.)

![](img/dc317dd5d49b1e251f8b6236a66beb18_253_0.png)

Figure 4.37h

![](img/dc317dd5d49b1e251f8b6236a66beb18_253_1.png)

Figure 4.37i

![](img/dc317dd5d49b1e251f8b6236a66beb18_253_2.png)

Figure 4.37j

Work your way through the steps to insert the graph into the current worksheet. The result is shown in Figure 4.37k. The graph in Figure 4.37j has been dragged so that it is next to the table of values in the worksheet.

![](img/dc317dd5d49b1e251f8b6236a66beb18_254_0.png)

## EXAMPLE 4.63

Use a spreadsheet to sketch the graph of g(x) = 0.2x^2 + 15.

SOLUTION The first step to graph this function is to make a table of values. But, we are going to need more values since this function is more involved than in the previous example. Instead of typing in each value of x we wish to use, we are going to let the spreadsheet “fill” in the values using the pattern we establish. First enter x and f(x) in Cells A1 and B1, respectively. Then enter -6 in Cell A2, -5.5 in Cell A3, -5 in Cell A4, and -4.5 in Cell A5. (See Figure 4.38a.) Since the pattern is obvious we are going to ask the spreadsheet to extend that pattern until we get to an x-value of 5. You do that by highlighting the first four cells of values (it doesn’t have to be four) and then dragging down Column A. The first step is to highlight the Cells A2, A3, A4, and A5 and then place the cursor on the bottom right corner of that rectangle. (See Figure 4.38b.) Drag the cursor down Column A until the value of 5 appears. When you release the mouse key, the column is filled with the values from -6 to 5 in increments of 0.5, as shown in Figure 4.38c. Next, enter the function in Cell B2. The function has an exponent that must be entered using the caret. Enter =0.2*A2^2+15, as shown in the Function Bar in Figure 4.38d. After typing in the function, copy that cell down Column B, as far as there are values in Column A. After the formula is being copied down Column B, you should see a Column B filled with values as in Figure 4.38e. When the table of values has been completed, the graph can be constructed. Follow the same steps as before: highlight the table, click on Chart Wizard, select XY (scatter), and follow the steps to produce the graph shown in Figure 4.38f. You can change the appearance of the graph by selecting different parts of the graph. For example, to see some of the options for changing the x-axis, first left click on the values for the x-axis and then right click while the x-axis is highlighted.

![](img/dc317dd5d49b1e251f8b6236a66beb18_254_1.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_254_2.png)

## EXAMPLE 4.63 (Cont.)

(You can tell the x-axis is highlighted by the two dots on either end.) A right click will bring up a pop up menu. Select Format Axis (or Axis Options). Selecting Format Axis will cause another pop up menu to be displayed. The options for changing the x-axis are shown on the tabs. The best way to learn what these options do is to try them. You can do the same with the y-axis: left click on it to select it, right click to bring up the Format Axis (or Axis Options) menu, and so on. You can also change the format of the graph by right clicking on other parts, such as the Plot Area or the Chart Area. One more important point while we are on this example. If you are not satisfied with the graph, you can change one or more of the x-values and the graph will change along with the values. In Figure 4.38g the last x-value in the table, 5, was changed to 10. Press the TAB key and you will see the corresponding value for f(x) change. Then click in the graph area and the graph will be extended to include these new coordinates. This is one way to change the graph once you've completed the process. In the next example, we will discuss another way to make the graph more flexible to meet your needs.

![](img/dc317dd5d49b1e251f8b6236a66beb18_255_0.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_255_1.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_255_2.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_255_3.png)
