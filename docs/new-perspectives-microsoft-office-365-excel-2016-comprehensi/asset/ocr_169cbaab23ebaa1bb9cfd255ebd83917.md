+   12. In the Documentation worksheet, insert the reel PNG picture file located in the ExcelC > Case1 folder included with your Data Files.
+   13. Make the following changes to the picture:
+      a. Resize the picture to cover the range C1:E5.
+      b. Recolor the picture with Orange, Accent color 2 Light.
+      c. From the Artistic Effects button in the Adjust group of the Picture Tools Format tab, apply the Pencil Sketch effect (the fourth effect in the first row of the Artistic Effects gallery) to the picture.
+   14. Save the workbook, and then close it.

# Case Problem 2

Data File needed for this Case Problem: Bronco.xlsx

**Bronco Design** Peter Hampstein owns FPS owns Bronco Design, a website design firm located in Erie, Pennsylvania. The company just received a contract to create a new website for Kinman Brothers Grocery store, a local chain of stores in northwestern Pennsylvania. The website must be ready to go live in six weeks. To keep the project on schedule, Peter wants to create a Gantt chart (a graphical representation of a project with each phase represented as a horizontal bar, with vertical lines superimposed that indicate the current date to show the progress of the project versus time). Peter asks you to develop an Excel workbook containing the Gantt chart. Complete the following:

+   1. Open the **Bronco** workbook located in the ExcelC > Case2 folder included with your Data Files, and then save the workbook as **Bronco Design** in the location specified by your instructor.
+   2. In the Documentation worksheet, enter your name and the date.
+   3. In the Production Schedule worksheet, in the range A7:A14, enter formulas to calculate the percentage of each task that has been completed given the task's start and stop dates and the current date in cell D5. *(Hint: The percentage equals the number of days from the current date shown in cell D5 to the task's start date in column C divided by the number of days allotted to complete each task.)*
+   4. Replace the percentages in the range A7:A14 with the 5 Quarters icon set, and then edit the icon set as follows:
+      • Display the full circle when the cell's value is greater than or equal to 1.
+      • Display the three-quarter circle when the cell's value is from 0.75 up to 1.
+      • Display the half circle when the cell's value is from 0.5 up to 0.75.
+      • Display the quarter circle when the cell's value is from 0.25 up to 0.5.
+      • Display an empty circle when the cell's value is less than 0.25.
+      • Show only the icons in the selected range and not the cell values.

Explore 5. Create a conditional formatting rule that places a blue right border in the Gantt chart cells that fall on the current date as specified in cell D5. To create the rule, select the range E7:AU14, click the Conditional Formatting button, click New Rule, and then in the dialog box, click the "Use a formula..." option. Create the highlight rule for the cells in the range using the formula

```
=IF(E$4=$D$5,TRUE,FALSE)
```

which tests whether the date values in the fourth row of the table are equal to current date value in cell D5. If the function returns the value true, the cell should display a blue right border.