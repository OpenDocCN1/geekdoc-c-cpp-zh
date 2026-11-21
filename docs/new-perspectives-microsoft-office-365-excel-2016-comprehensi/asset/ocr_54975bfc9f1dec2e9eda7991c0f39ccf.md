# Figure 12-29 Excel customization options

| Excel Options | Customization Option |
| :--- | :--- |
| Formulas options | Turn on and off Formula AutoComplete |
| Save options | Select the default file format for saving workbooks |
| | Set the length of time in minutes to create an AutoRecover file |
| | Set the default location for Excel workbook files |
| Advanced options, Display section | Set the number of recent documents to show in the Office menu |
| | Show all workbook windows as separate icons on the Windows taskbar |
| Advanced options, Editing options section | Automatically format percent values in the Percent style |
| | Turn on or off AutoComplete for cell values |
| | Change the behavior of the Enter key |

# Controlling How Excel Recalculates Formulas

Excel automatically recalculates any formula when the input cells to that formula are changed. This process works seamlessly when the workbook is small and few formulas are involved. However, when the workbook increases in size—think several worksheets with thousands of rows with multiple formulas for each row—this process slows noticeably as Excel recalculates tens of thousands of formulas. One way to solve this problem is to change how Excel handles recalculation. You can choose from the following options:
• **Automatic**—all dependent formulas are recalculated every time a change is made to their input cells.
• **Automatic except for data tables**—automatic recalculation is done for all dependent formulas except for formulas within data tables created with the Data Tables feature.
• **Manual**—no recalculation is done except when manually requested by the user.

To manually recalculate the contents of the workbook, press the F9 key, or click the Calculate Now button in the Calculation group on the Formulas tab. You can define calculation options on the Formulas tab in the Excel Options dialog box or by clicking the Calculation Options button in the Calculation group on the Formulas tab.

Another way to speed up a large workbook is to reduce the number of iterative calculations used in performing what-if analyses involving goal seeking. You can set this value using the Enable iterative calculation check box on the Formulas tab in the Excel Options dialog box.

Cooking Craft has a few stores operating in Europe, and several more opening in Asia and South America. Marta wants you to examine how Excel could be customized to help her collaborate with colleagues and clients in different countries.

# Developing a Workbook for International Clients

Businesses increasingly need their employees to develop reports and analysis for international customers. If you are creating a workbook that will be viewed by clients in another country, you may need to check the standards for rendering times, dates, currency, and numbers for use in the country of interest. For example, countries differ in terms of how they use blank spaces, commas, and periods to mark decimal places and number groups. Figure 12-30 shows how the same number will be represented in several different countries.