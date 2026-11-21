
## Modifying a Data Bar Rule

The lengths of the data bars are determined based on the values in the selected range. The cell with the largest value contains a data bar that extends across the entire width of the cell, and the lengths of the other bars in the selected range are determined relative to that bar. In some cases, this will result in the longest data bar overlapping its cell’s data value, making it difficult to read. You can modify the length of the data bars by altering the rules of the conditional format.

**TIP**
With negative values, the data bars originate from the center of the cell — negative bars extend to the left, and positive bars extend to the right.

The longest data bar is in cell D5, representing a count of 97 respondents. The length of every other data bar is proportional to this length. However, because it is the longest, it also overlaps the value of the cell. You will modify the data bar rule, setting the maximum length to 120 so that the bar no longer overlaps the cell value.

### To modify the data bar rule:

- 1. Select the range C5:D10 containing the data bars.
- 2. On the Home tab, in the Styles group, click the Conditional Formatting button, and then click Manage Rules. The Conditional Formatting Rules Manager dialog box opens, displaying all the rules applied to any conditional format in the workbook.
- 3. Make sure Current Selection appears in the Show formatting rules for box. You’ll edit the rule applied to the current selection—the data bars in the Market Summary worksheet.
- 4. Click the Edit Rule button to open the Edit Formatting Rule dialog box. You want to modify this rule so that the maximum value for the data bar is set to 120. All data bar lengths will then be defined relative to this value.
- 5. In the Type row, click the Maximum arrow, and then click Number.
- 6. Press the Tab key to move the insertion point to the Maximum box in the value row, and then type 120. See Figure 4-46.

Figure 4-46 Edit Formatting Rule dialog box

![](img/bfb362756a85d7209eea121a5a434438_283_0.png)

- 7. Click the OK button in each dialog box, and then select cell A4. The lengths of the data bars are reduced so that no cell values are obscured. See Figure 4-47.

Figure 4-47 Revised data bars

![](img/bfb362756a85d7209eea121a5a434438_284_0.png)

- 8. Save the workbook.

You have finished your work on the Backspace Gear workbook. Haywood is pleased with the charts you created and feels that they provide useful visuals for anyone considering his business proposal.

## Session 4.2 Quick Check

- 1. What is the difference between a line chart and a scatter chart?
- 2. A researcher wants to plot weight versus blood pressure. Should the researcher use a line chart or a scatter chart? Explain why.
- 3. What are major tick marks, minor tick marks, and chart gridlines?
- 4. How do you change the scale of a chart axis?
- 5. What is the difference between the chart area and the plot area?
- 6. What is a histogram?
- 7. When would you use a waterfall chart?
- 8. What are sparklines? Describe the three types of sparklines.
- 9. What are data bars? How do data bars differ from sparklines?

## Review Assignments

Data File needed for the Review Assignments: Market.xlsx

Haywood is creating another workbook that will have market survey data on competing manufacturers as well as more demographic data on potential Backspace Gear customers. He wants you to add charts to his workbook that show this data graphically. Complete the following:

- 1. Open the **Market** workbook located in the Excel 4 > Review folder included with your Data Files, and then save the workbook as **Market Analysis** in the location specified by your instructor.
- 2. In the Documentation worksheet, enter your name in cell B3 and the date in cell B4.
- 3. In the Business Loan worksheet, enter the data values and formulas required to calculate the monthly payment on a business loan of $225,000 at 6.2% annual interest to be repaid in 15 years. Calculate both the monthly payment and the size of the annual payment.
- 4. In the Market Analysis worksheet, use the data in the range A4:B9 to create a pie chart in the range A11:C24 that shows information about competitors in the Northwest region.
- 5. Apply the Style 11 chart style to the pie chart, and then move the legend to the left side of the chart. Place the data labels on the inside end of each pie slice.
- 6. In the Market Tables worksheet, create a clustered column chart of the data in the range A5:F10 to show how many units each competitor sold in the Northwest region in the past five years.
- 7. Move the chart to the Market Analysis worksheet, and then resize it to cover the range E4:L13. Change the chart title to **Units Sold**. Apply the Style 9 chart style to the chart. Add both primary major horizontal and vertical gridlines. Change the fill color of the chart area to the Gold Accent 4, Lighter 80% theme color and the fill color of the plot area to white. Move the legend to the right side of the chart area.
- 8. In the Market Tables worksheet, use the data in the range A5:F10 to create a stacked column chart. Move the chart to the Market Analysis worksheet, and then resize it to cover the range E15:L24.
- 9. Change the chart title to **Total Units Sold**. Format the chart with the same fill colors and gridlines you used the clustered column chart. Move the legend to the right side of the chart.
- 10. In the Market Tables worksheet, select the nonadjacent range A5:F5,A11:F11,A29:F29, and then create a combination chart with Total Units as a clustered column chart and Total Revenue as a line chart displayed on the secondary axis.
- 11. Move the chart to the Market Analysis worksheet, and then resize it to cover the range E26:L40. Change the chart title to **Units Sold and Revenue**. Format the chart with the same fill colors and gridlines you used the clustered column chart. Remove the chart legend.
- 12. Add axis titles to the primary and secondary vertical axes with the title **Total Units** on the primary axis and **Total Revenue** on the secondary axis. Rotate the secondary axis text down. Change the color of the scales and axis titles for the primary and secondary axes to match the color of the clustered column chart and the line chart.
- 13. Change the scale of the Total Revenue axis to go from $3,500,000 to $5,000,000 in intervals of $250,000.
- 14. In the Market Tables worksheet, select the range A23:A28,F23:F28 containing the final year revenue for each brand, and then create a Pareto chart based on this data. Move the chart to the Market Analysis worksheet, and then resize it to cover the range A26:C40.
- 15. Change the chart title to **Market Revenue (2017)**. Format the chart with the same fill colors and gridlines you used the clustered column chart.
- 16. In the Survey Data worksheet, create a histogram of the distribution of customer ages in the range E7:E506. Change the chart title to **Age Distribution**. Resize the chart to cover the range G4:P22 in the Survey Data worksheet.
- 17. Change the width of the histogram bins to 5 units.
- 18. In the Market Analysis worksheet, add gradient fill orange data bars to the values in the range B5:B9. Set the maximum value of the data bars to 0.6.
- 19. In the range C5:C9, insert line sparklines based on the data in the range B15:F19 of the Market Tables worksheet to show how the competitors' share of the market has changed over the past five years.
- 20. Save the workbook, and then close it.

## Case Problem 1

Data File needed for this Case Problem: Stefamek.xlsx

### Stefamek Budget

Edmund and Lydia Stefamek of Little Rock, Arkansas, are using Excel to track their family budget to determine whether they can afford the monthly loan payments that would come with the purchase of a new house. The couple are considering a $285,000 mortgage at a 4.30 percent interest rate to be paid back over 25 years. They want to know the impact that this mortgage will have on their budget. Complete the following:

- 1. Open the Stefamek workbook located in the Excel 4 > Case1 folder included with your Data Files, and then save the workbook as Stefamek Budget in the location specified by your instructor.
- 2. In the Documentation worksheet, enter your name in cell B3 and the date in cell B4.
- 3. In the Budget worksheet, in the range B3:B8, enter the parameters for a $285,000 mortgage at 4.3% annual interest paid back over 25 years. Calculate the interest rate per month and the total number of payments.
- 4. In cell B10, calculate the amount of the monthly payment needed to pay back the mortgage.
- 5. In the range C11:N15, calculate the total income from Edmund and Lydia's monthly salaries.
- 6. In the range C22:N22, use an absolute reference to insert the monthly mortgage payment you calculated in cell B10.
- 7. In the range C24:N24, calculate Edmund and Lydia's total expenses per month.
- 8. In the range C25:N25, calculate the couple's monthly net income by adding their income and their expenses. (Note that expenses are entered as negative values.)
- 9. In the range C28:C40, calculate the averages for the income and expenses from the 12-month budget.
- 10. In the range C28:C40, add data bars to the values. Note that negative data bars are displayed to the left of the center point in the cell, whereas positive data bars are displayed to the right.
- 11. In the range D28:D40, insert line sparklines using the values from the range C13:N25 to show how the different budget entries change throughout the year.
- 12. Create a pie chart of the income values in the range B28:C29 to show the breakdown of the family income between Edmund and Lydia. Resize the chart to cover the range E27:I40. Change the chart title to Income and apply the Style 3 chart style to chart.
- 13. Create a pie chart of the expenses values in the range B31:C38. Resize the chart to cover the range J27:N40. Change the chart title to Expenses and apply the Style 3 chart style to the chart. Change the position of the data labels to callouts. If any data labels appear to overlap, select one of the overlapping data labels, and drag it to another position.
- 14. Save the workbook, and then close it.
