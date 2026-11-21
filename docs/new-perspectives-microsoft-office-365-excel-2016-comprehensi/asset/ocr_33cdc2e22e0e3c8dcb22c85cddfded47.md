+   15. Use the Quick Analysis tool to calculate the cumulative total of the GDD values from the range G5:G112, placing those values in the range H5:H112.
+   16. In cell B9, enter 5/12/2017, which is the date the farm will start planting the soybean crop.
+   17. In cell J5, enter a formula to display the date from cell B9. In cell J6, enter a formula to increase the date in cell J5 by one day. Copy the formula in cell J6 to the range J6:J112 to enter the dates for the growing season.
+   18. In cell B8, enter M070 as the maturity group for the current soybean hybrid.
+   19. In cell B10, use the VLOOKUP function to retrieve the cumulative GDD value for the M070 hybrid. (Hint: The range L12:M21 displays the cumulative GDD for each maturity group.)
+   20. In cell I5, enter an IF function that tests whether the cumulative GDD value in cell H5 is greater than the maturity value in cell B10. Use an absolute reference to cell B10. If the condition is true, return the text string “Ready”; otherwise, return the text “Not Ready”. Copy the formula to the range I5:I112.
+   21. In cell B11, insert a VLOOKUP function using the values in the columns I and J that returns the date on which the Harvest Ready value is first equal to the text string “Ready”.
+   22. In cell B12, calculate the number of days between planting and harvesting by subtracting the planting date (cell B9) from the harvest date (cell B11).
+   23. Save and close the workbook.

# Case Problem 1

Data File needed for this Case Problem: Gorecki.xlsx

**Gorecki Construction** Stefan Gorecki is the owner of Gorecki Construction, a small construction firm in Chester, Pennsylvania. He wants to use Excel to track his company’s monthly income and expenses and then use that information to create a monthly budget. Stefan has already entered the raw data values but has asked you to complete the workbook by adding the formulas and functions to perform the calculations. Complete the following:

+   1. Open the Gorecki workbook located in the Excel3 > Case1 folder, and then save the workbook as Gorecki Budget in the workbook specified by your instructor.
+   2. In the Documentation worksheet, enter your name in cell B3 and the date in cell B4.
+   3. The budget values are entered based on the end-of-month values. In the Monthly Budget worksheet, enter the date 31-Jan-18 in cell F4 and 28-Feb-18 in cell G4. Use AutoFill to fill in the remaining end-of-month date in the range G4:P4.
+   4. Calculate the company’s total monthly income by selecting the range E6:P7 and using the Quick Analysis tool to insert the SUM function automatically into the range E8:P8.
+   5. Calculate the company’s total cost of goods sold by selecting values in range E10:P11 and using the Quick Analysis tool to insert the SUM function automatically into the range E12:P12.
+   6. In the range E14:P14, calculate the company’s monthly gross profit, which is equal to the difference between the monthly income and the monthly cost of goods sold.
+   7. Select the expenses entered into the range E17:P26, and use the Quick Analysis tool to insert the sum of the monthly expenses into the range E27:P27.
+   8. In the range E29:P29, calculate the company’s net income equal to the difference between its gross profit and its total expenses.
+   9. Select the values in the range E29:P29, and then use the Quick Analysis tool to insert a running total of the company’s net income into the range E30:P30.
+   10. Calculate the year-end totals for all financial categories by selecting the range E6:P29 and using the Quick Analysis tool to insert the sum of each row into the range Q6:Q29. Delete the content of any cells that do not contain financial figures.