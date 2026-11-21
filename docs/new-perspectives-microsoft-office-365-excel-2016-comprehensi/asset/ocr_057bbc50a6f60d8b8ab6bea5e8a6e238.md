# Figure 3-15 Excel error values

| Error Value | Description |
| :--- | :--- |
| #DIV/0! | The formula or function contains a number divided by 0. |
| #NAME? | Excel doesn't recognize text in a formula or function, such as when the function name is misspelled. |
| #N/A | A value is not available to a function or formula, which can occur when a workbook is initially set up prior to entering actual data values. |
| #NULL! | A formula or function requires two cell ranges to intersect, but they don't. |
| #NUM! | Invalid numbers are used in a formula or function, such as text entered in a function that requires a number. |
| #REF! | A cell reference used in a formula or function is no longer valid, which can occur when the cell used by the function was deleted from the worksheet. |
| #VALUE! | The wrong type of argument is used in a function or formula. This can occur when you reference a text value for an argument that should be strictly numeric. |

Error values themselves are not particularly descriptive or helpful. To help you locate the error, an error indicator appears in the upper-left corner of the cell with the error value. When you point to the error indicator, a ScreenTip appears with more information about the source of the error. Although the ScreenTips provide hints as to the source of the error, you will usually need to examine the formulas in the cells with error values to determine exactly what went wrong. Jane wants you to test the workbook. You’ll change the value of cell B4 from a number to a text string, creating an error in the Yield worksheet.

# To create an error value:

+   1. In cell B4, enter the text string **137 acres**. After you press the Enter key, the #VALUE! error value appears in cells whose formulas use the value in cell B4 either directly or indirectly, indicating that the wrong type of argument is used in a function or formula. In the Yield worksheet, the value in cell B4 affects the values of cells B21 and B23. See Figure 3-16.

# Figure 3-16 Error value in the worksheet

| | A | B | C | D | E | F |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 4 | Total Corn Crop (acres) | 137 acres | | | | |
| 5 | | | | | | |
| 6 | Sample Plot | | | | | |
| 7 | Number of Rows | 6 | | Square Feet in an Acre | 43,560 | |
| 8 | Row Width (ft.) | 2.5 | | Standard Corn Moisture Content | 15.50% | |
| 9 | Row Length (ft.) | 294 | | Pounds of Corn in a Bushel | 56 | |
| 10 | Sample Area (acres) | 0.29 | | Market Price per Bushel | $3.85 | |
| 11 | | | | | | |
| 12 | Corn Weight | | | | | |
| 13 | Sample Weight (lbs.) | 1922 | | | | |
| 14 | Moisture Content | 16.30% | | | | |
| 15 | Dry Weight (lbs.) | 1609 | | | | |
| 16 | Market Weight (lbs.) | 1304 | | | | |
| 17 | | | | | | |
| 18 | Yield | | | | | |
| 19 | Sample Bushels | 34 | | | | |
| 20 | Bushels per Acre | 146 | | | | |
| 21 | Total Yield (bushels) | #VALUE! | | | | |