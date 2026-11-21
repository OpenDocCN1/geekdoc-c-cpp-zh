9. Create a scenario summary report of the four scenarios proposed by Irena, displaying their impact on total revenue, total expenses, and net income. Move the worksheet to the end of the workbook.

10. Create a Scenario PivotTable report of the four scenarios displaying the total revenue, total expenses, and net income under each scenario, formatted using the Currency style with no decimal places. Remove the filter from the PivotTable, and in cell A1 enter Scenario Report as the sheet title, formatting using the Title cell style.

11. Add a PivotChart of the PivotTable displaying the data as a clustered column chart positioned over the range A8:D20. Format the chart to make it easy to read and interpret.

12. The Product Line worksheet lists five snow blower models produced and sold by Cultivare Tool. Use Solver to find the product mix that maximizes the value in cell C24 by changing the values in the range B11:F11 under the following constraints:

+   - The total snow blowers produced and sold as indicated in cell C19 must be 6000.
+   - At least 700 of each model, as specified in the range B11:F11, must be produced and sold.
+   - The values in the range B11:F11 must be integers.
+   - The values in the range K29:K48 must be greater than or equal to zero because Cultivare Tool cannot produce more snow blowers than the available parts.

13. Enter Maximum Net Income in cell A26 formatted using the Accent2 cell style. Save the Solver model you just created to the range A27:A34.

14. Change the values in the range B11:F11 to 1200 units of each model, and then rerun Solver to find the product mix that minimizes the total material cost in cell C21 subject to the same constraints you used for the Maximum Net Income model.

15. Enter Minimum Material Cost in cell A36 formatted using the Accent2 cell style. Save the Solver model to the range A37:A44.

16. Restore the values in the range B11:F11 to 1200 units of each model is produced. Load the Maximum Net Income model into Solver, and then run Solver. Create an answer report, and then move the Answer Report worksheet to the end of the workbook.

17. In the Product Line worksheet, in the merge cell C26, enter notes indicating which snow blower parts are a binding constraint on the Maximum Net Income solution.

18. Save the workbook, and then close it.

# Case Problem 1

Data File needed for this Case Problem: Seminar.xlsx

Paget Integrated Solutions Constance Pagett is the owner of Paget Integrated Solutions, a Web technology consulting firm based in Seattle, Washington. Pagett is planning a seminar on Web applications with a popular guest speaker to take place in Houston, Texas, next spring. She wants your help in generating a budget for the seminar that will incorporate the fixed, variable, and mixed costs to determine under what conditions the seminar will be profitable for her company. Complete the following:

+   1. Open the Seminar workbook located in the Excel10 > Case1 folder included with your Data Files, and then save the workbook as Seminar Budget in the location specified by your instructor.
+   2. In the Documentation worksheet, enter your name and the date.
+   3. Constance hopes to attract 100 people to the seminar at a cost of $120 per person. In the Budget worksheet, enter these values in the range B5:B6. Calculate the total revenue in cell B7.
+   4. Each participant will receive training materials worth $35 and a goodie bag worth $15. Enter these values into the range B10:B11. Calculate the total variable costs in cell B12 based on the number of attendees entered in cell B5.