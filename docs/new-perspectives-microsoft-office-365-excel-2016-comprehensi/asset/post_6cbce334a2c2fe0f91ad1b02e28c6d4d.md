
5. Click the Show button, and then click the Close button. The Income worksheet updates to reflect the revised scenario, which results in net income decreasing from $335,000 to $250,000. See Figure 10-26.

### Figure 10-26 Revised Spring Sale scenario

| | A | B |
|---|---|---|
| 5 | | Revenue |
| 6 | Units Produced and Sold | 15,000 |
| 7 | Average Price per Unit | $310 |
| 8 | Total Revenue | $ 4,650,000 |
| 10 | Variable Expenses | |
| 11 | Units Produced | 15,000 |
| 12 | Average Material Cost per unit | $195 |
| 13 | Total Material Cost | 2,925,000 |
| 14 | Average Manufacturing Cost per Unit | $70 |
| 15 | Total Manufacturing Cost | 1,050,000 |
| 16 | Total Variable Expenses | $ 3,775,000 |
| 18 | Fixed Expenses | |
| 19 | Salaries and Benefits | $ 775,000 |
| 20 | Shipping and Distribution | 100,000 |
| 21 | Stocking and Storage | 85,000 |
| 22 | Advertising | 75,000 |
| 23 | Total Fixed Expenses | $ 1,035,000 |
| 25 | Summary | |
| 26 | Total Revenue | 4,650,000 |
| 27 | Total Expenses | 4,400,000 |
| 28 | Net Income | $ 250,000 |

6. Open the Scenario Manager dialog box, and then double-click Status Quo in the Scenarios box to return the Income worksheet to the original values. Leave the Scenario Manager dialog box open.

## Creating Scenario Summary Reports

Although scenarios can help you make important business decisions, repeatedly switching scenarios can become time consuming. To compare the results from multiple scenarios on a single worksheet, you can create a report either as an Excel table or as a PivotTable. Irena wants you to create both types of reports with the four scenarios you generated for Cultivare Tool, starting with a summary report that appears in an Excel table.

- Creating a Summary Report or a Scenario PivotTable Report
  - On the Data tab, in the Forecast group, click the What-If Analysis button, and then click Scenario Manager.
  - Click the Summary button.
  - Click the Scenario summary or Scenario PivotTable report option button.
  - Select the result cells to display in the report.
  - Click the OK button.

To create a scenario summary report, you must identify which result cells you want to include in the report. Irena is interested in the following result cells—cell B26 (Total Revenue), cell B27 (Total Expenses), and cell B28 (Net Income). You’ll display these values along with the values of the input cell defined by the scenario in your report.

### To create the scenario summary report:

- 1. In the Scenario Manager dialog box, click the **Summary** button. The Scenario Summary dialog box opens, allowing you to create a scenario summary report or a scenario PivotTable report. You want to create a scenario summary report.
- 2. Verify that the **Scenario summary** option button is selected.
- 3. Make sure that the reference in the Result cells box is selected, and then in the Income worksheet, select the range **B26:B28** to enter the range reference for the result cells you want to display in the report.
- 4. Click the **OK** button. The scenario summary report is inserted in the workbook as a new worksheet.
- 5. Move the **Scenario Summary** worksheet to the end of the workbook. See Figure 10-27.

### Figure 10-27 Scenario Summary report

![](img/bfb362756a85d7209eea121a5a434438_660_0.png)

TIP Use the outline tools to hide and expand different parts of the scenario summary report.

The scenario summary report displays the values of the changing cells and result cells under each scenario. Each scenario is listed by name, and the current worksheet values are also displayed. Note that the report uses the defined names you created earlier to identify the changing and result cells. The defined names make the report simpler to interpret.

Next, Irena wants to compare the scenarios using a PivotTable report. As the name implies, a Scenario PivotTable report displays the results from each scenario as a PivotTable field in a PivotTable.

### To create the Scenario PivotTable report:

- 1. Go to the **Income** worksheet, and then open the Scenario Manager dialog box.
- 2. Click the **Summary** button to open the Scenario Summary dialog box, and then click the **Scenario PivotTable report** option button.
- 3. Click the OK button. The Scenario PivotTable sheet is inserted in the workbook and contains the scenario values in a PivotTable.
- 4. Move the Scenario PivotTable worksheet to the end of the workbook, and then change the zoom level of the worksheet to 120%. See Figure 10-28.

### Figure 10-28 Scenario PivotTable report

![](img/bfb362756a85d7209eea121a5a434438_661_0.png)

Irena wants you to edit the scenario PivotTable to make it easier to read but not filter it. Then, she wants you to generate a PivotChart of revenue, expenses, and net income under each scenario.

### To edit and format the PivotTable report:

- 1. In the PivotTable Fields pane, in the VALUES box, click the Total_Revenue button, and then click Value Field Settings. The Value Field Settings dialog box opens.
- 2. Click the Number Format button to open the Format Cells dialog box, click Currency in the Category box, change the number of decimal places to 0, and then click the last entry ($1,234) in the Negative numbers box to display negative currency values in a red font enclosed in parentheses.
- 3. Click the OK button in the Format Cells dialog box, and then click the OK button in the Value Field Settings dialog box. The number format is applied to the Total_Revenue cells.
- 4. Repeat Steps 1 through 3 for the Total_Expenses and the Net_Income buttons in the Values box to apply the same number format.
- 5. In the PivotTable Fields pane, in the FILTERS box, click the $$56:$S87,$SB... button, and then click Remove Field. You will not filter the PivotTable.
- 6. In cell A1, enter Scenario PivotTable, and then format the text with the Title cell style. See Figure 10-29.

### Figure 10-29 Formatted PivotTable report

| Row Labels | Total_Revenue | Total_Expenses | Net_Income |
|---|---|---|---|
| Expanded Operations | $4,757,000 | $4,460,000 | $297,000 |
| Reduced Operations | $3,350,000 | $3,095,000 | $255,000 |
| Spring Sale | $4,650,000 | $4,400,000 | $250,000 |
| Status Quo | $4,020,000 | $3,720,000 | $300,000 |

Irena wants you to display the results of this table in a PivotChart. You'll do this from the PivotTable Tools Analyze tab.

### To create the PivotChart with the scenario results:

- 1. Click cell A3 to select the PivotTable.
- 2. On the ribbon, click the PivotTable Tools Analyze tab. In the Tools group, click the PivotChart button to open the Insert Chart dialog box.
- 3. If it is not already selected, click the Clustered Column chart type (the first chart subtype in the Column section), and then click the OK button.
- 4. Move and resize the embedded chart so that it covers the range A8:D19.
- 5. On the ribbon, click the PivotChart Tools Analyze tab. In the Show/Hide group, click the Field Buttons button to hide the field buttons in the chart. See Figure 10-30.

### Figure 10-30 Scenario PivotChart

![](img/bfb362756a85d7209eea121a5a434438_662_0.png)

- 6. Save the workbook.

Based on the income statements from the different scenarios, Irena can expect a net income from the power mower sales ranging from $250,000 to $300,000 per year.

## Teamwork: Merging Scenarios

In a business, several workbooks often track the same set of figures and evaluate the same set of scenarios. Colleagues can share scenarios by merging the scenarios from multiple workbooks into one workbook. The Scenario Manager dialog box includes a Merge button that you can use to merge scenarios from different workbooks. The scenarios merge into the active sheet. It’s easier to merge scenarios if all of the what-if analyses on the different worksheets and workbooks are identical. All of the changing cells from the merged scenario must correspond to changing cells in the active workbook and worksheet. By sharing scenarios, a team can more easily explore the impact of different financial situations, ensuring that the entire team is always working from a common set of assumptions and goals.

In this session, you used scenarios to examine the impact of different financial scenarios on the profitability of Cultivare Tool’s line of power mowers. In the next session, you’ll explore how by emphasizing different power mower models within its lineup, Cultivare Tool can increase the profitability of its operations.

## Session 10.2 Quick Check

- 1. What is one advantage of scenarios over data tables?
- 2. What should you do before creating a scenario report to make the entries on the report easier to interpret?
- 3. What are changing cells in a scenario?
- 4. Where do you define result cells in the Scenario Manager?
- 5. How do you display a scenario in the active worksheet?
- 6. How do you create a scenario PivotTable report?
