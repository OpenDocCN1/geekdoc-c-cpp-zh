the constraint in the range B11:E11 that the company produce and sell at least 2,500 of each model turned out to be nonbinding. Once Colitavare Tool was limited to producing exactly 12,000 mowers and was limited by the available parts on hand to manufacture those mowers, the optimal product mix would have resulted in the company producing at least 2,500 of each mower model anyway.
The last column in the Constraints section shows the slack for each constraint. The slack is the difference between the value in the cell and the value at the limit of the constraint, showing how close the constraint came to be a binding constraint. A binding constraint always shows a slack of 0, while nonbinding constraints show a nonzero value. For example, the slack for cell 128, the number of 8" wheels remaining in stock, is 2,967. This indicates that when Solver found the optimal product mix, there were still 2,967 of those wheels in stock, ready to be used. As a result, the availability of 8" wheels was not a limiting factor in the solution.

# Decision Making: Choosing a What-If Analysis Tool

Part of performing an effective what-if analysis is deciding which what-if analysis tool to use. Each tool has its own set of advantages and disadvantages. Data tables are best used when you want to perform several what-if analyses involving one or two input cells and you need to display the analysis in a tabular format. Data tables can also be easily displayed as charts, providing a visual picture of the relationship between your input values and the result values. For what-if analyses involving more than two input cells, you must create a scenario. Scenario summary tables and scenario PivotTables can be used to obtain a quick snapshot of several possible outcomes, and scenarios can be merged and shared among several workbooks. Data tables and scenarios can provide a lot of information, but they cannot easily deliver a single solution or “best outcome.” If you need to maximize or minimize a value, you must use Solver. You can also use Solver to set a calculated cell to a specific value. However, if you don’t need to specify any constraints on your solution, it is generally quicker and easier to use Goal Seek.

# Saving and Loading Solver Models

Sometimes you might want to apply several Solver models to the same data. For example, in addition to knowing what product mix maximizes the company's net income, Irena wants to know what product mix minimizes the company's total cost spent on materials. To determine this, you would create another Solver model. However, creating a new model in the worksheet overwrites the previous model. If you later wanted to rerun the first model, you would have to reenter its parameters. However, you can store the Solver parameters within worksheet cells that you can later retrieve and use to reload and run that Solver model.

# Saving and Loading a Solver Model

+   - Open the Solver Parameters dialog box.
+   - Click the Load/Save button.
+   - Select an empty range containing the number of cells specified in the dialog box, and then click the Save button.
+   - Select the range containing the saved model, and then click the Load button.