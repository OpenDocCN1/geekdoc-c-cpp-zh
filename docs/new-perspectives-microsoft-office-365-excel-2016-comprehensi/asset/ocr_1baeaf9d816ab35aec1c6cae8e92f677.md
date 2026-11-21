# Hiding and Unhiding Rows, Columns, and Worksheets

Workbooks can become long and complicated, filled with formulas and data that are important for performing calculations but are of little interest to readers. In those situations, you can simplify these workbooks for readers by hiding rows, columns, and even worksheets. Although the contents of hidden cells cannot be seen, the data in those cells is still available for use in formulas and functions throughout the workbook.

Hiding a row or column essentially decreases row height or column width to 0 pixels. To hide a row or column, select the row or column heading, click the Format button in the Cells group on the Home tab, point to Hide & Unhide on the menu that appears, and then click Hide Rows or Hide Columns. The border of the row or column heading is doubled to mark the location of hidden rows or columns.

A worksheet often is hidden when the entire worksheet contains data that is not of interest to the reader and is better summarized elsewhere in the document. To hide a worksheet, make that worksheet active, click the Format button in the Cells group on the Home tab, point to Hide & Unhide, and then click Hide Sheet.

Unhiding redispays the hidden content in the workbook. To unhide a row or column, click in a cell below the hidden row or to the right of the hidden column, click the Format button, point to Hide & Unhide, and then click Unhide Rows or Unhide Columns. To unhide a worksheet, click the Format button, point to Hide & Unhide, and then click Unhide Sheet. The Unhide dialog box opens. Click the sheet you want to unhide, and then click the OK button. The hidden content is redisplayed in the workbook.

Although hiding data can make a worksheet and workbook easier to read, be sure never to hide information that is important to the reader.

Peter wants you to add the store ID used by Game Card to identify each item it sells. You will use Flash Fill to create these unique IDs.

# Using Flash Fill

Flash Fill enters text based on patterns it finds in the data. As shown in Figure 1-33, Flash Fill generates customer names from the first and last names stored in the adjacent columns in the worksheet. To enter the rest of the names, you press the Enter key to continue typing the names yourself, you press the Esc key.

# Figure 1-33 Text being entered with Flash Fill

| | A | B | C | D |
|---|---|---|---|---|
| 1 | First | Middle | Last | Full Name |
| 2 | Tobias | A. | Gregson | Tobias Gregson |
| 3 | Maria | R. | Sanchez | Maria Sanchez |
| 4 | Andrew | T. | Lewis | Andrew Lewis |
| 5 | Brett | K. | Carls | Brett Carls |
| 6 | Carmen | A. | Hu | Carmen Hu |
| 7 | Karen | M. | Schultz | Karen Schultz |
| 8 | Howard | P. | Gary | Howard Gary |
| 9 | Natalia | N. | Shapiro | Natalia Shapiro |
| 10 | Paul | O. | Douglas | Paul Douglas |

enter the first value to establish the pattern

start entering the text for the second value

Flash Fill generates the remaining full names based on the established pattern