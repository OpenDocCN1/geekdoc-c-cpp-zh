
## To apply a table style to an Excel table:

- 1. Go to the Events of Note worksheet, click cell A4, and then press the Ctrl+Shift+End keys. The entire range of the events is selected.
- 2. On the Home tab, in the Styles group, click the Format as Table button to open the gallery, and then click Table Style Medium 2 (the second table style in the first row in the Medium section). The Format As Table dialog box opens.
- 3. Make sure the range $A$4:$C$22 is specified as the data for your table and the My table has headers check box is checked, and then click the OK button. The selected range is converted to an Excel table with the table style applied.
- 4. On the Table Tools Design tab, in the Table Style Options group, click the First Column check box to insert a checkmark. The first column of the table (in column A) is formatted in bold. See Figure C-3.

### Figure C-3 Table style applied to the events list

![](img/bfb362756a85d7209eea121a5a434438_871_0.png)

Emma wants you to format the Excel table in the Events of Note worksheet so that table headers have a dark green fill and the first column has a light gold fill. You'll make these changes to the table style, save them as a custom style, and then apply the custom style to the Excel table.

## To create and apply the custom table style:

- 1. On the ribbon, click the Home tab. In the Styles group, click the Format as Table button, and then click New Table Style. The New Table Style dialog box opens. The Table Element box lists the 13 table elements you can format. The preview box shows the formatted table.
- 2. In the Name box, type EventTable as the name of the custom table style.
- 3. In the Table Element box, click Header Row, and then click the Format button. The Format Cells dialog box opens.
- 4. Click the Fill tab, and then in the Background Color palette, click the green color (the last color in the first row).
- 5. Click the OK button to return to the New Table Style dialog box. You can see the header row formatting in the Preview box.

> TIP
> You can create banded rows that cover more than one row with a color by increasing the value in the Stripe Size box.

- 6. In the Table Element box, click First Row Stripe, verify that 1 is entered in the Stripe Size box, and then click the Format button.
- 7. On the Fill tab, click the white color (the first color in the first row) in the Background Color palette, click the Font tab, click the Color arrow, click Black, click Text 1 from the first row, and then click the OK button.
- 8. In the Table Element box, click Second Row Stripe, and then verify that 1 is entered in the Stripe Size box.
- 9. Click the Format button, click the Fill tab, click the light green color (the last color in the third row) in the Background Color palette, and then click the OK button. The second color used in the banded rows will be light green.
- 10. In the Table Element box, click First Column, click the Format button, and click the Font tab, and click Regular in the Font style box, click the Fill tab, click the light gold color (the eighth color in the second row) in the Background Color palette, and then click the OK button. See Figure C-4.

### Figure C-4 Modify Table Style dialog box

![](img/bfb362756a85d7209eea121a5a434438_872_0.png)

custom table style name

bolded table elements have custom formatting

preview of the custom table style

click to make this the default style for all new Excel tables in this workbook

> TIP
> To make a table style available in every workbook, create the style in a blank workbook named Book.xltx in the XLStart folder.

- 11. Click the OK button. The EventTable style is added to the Table Styles gallery.
- 12. With the Excel table still selected, click the Format as Table button, and then click the EventTable table style in the Custom section at the top of the Style gallery. The table is formatted with the custom table style.

## Exploring Conditional Formats

Emma wants to present the information in the three calendar worksheets in a visually interesting and informative way. You’ll start by formatting the calendars in the Operation Calendar worksheet that describe each day of operation at the waterpark from May through September.

## Highlighting Cells

Emma added a legend to the worksheet that indicates how she wants the different days colored. Although you could edit the fill colors of selected cells to match the legend, it is more efficient to highlight the cells using conditional formatting based on the text entries in each cell. You’ll start by highlighting the days on which the waterpark is closed.

- **To highlight closed dates:**
- 1. Go to the Operation Calendar worksheet, click the Name Box arrow, and then click Operation_Dates. All of the cells in the worksheet containing the calendar days are selected.
- 2. On the Home tab, in the Styles group, click the Conditional Formatting button, point to Highlight Cells Rules, and then click Text That Contains. The Text That Contains dialog box opens. Instead of typing text, you’ll use the closed entry from the legend.
- 3. Scroll up and click cell C4, click the with box, and then click Custom Format. The Format Cells dialog box opens.
- 4. On the Fill tab, click the gray color (the first color in the third row) in the Background Color palette, and then click the OK button in each dialog box to return to the worksheet.
- 5. Select cell A1, and then scroll the worksheet to verify that only days containing the text “closed” have a gray fill.

To highlight the other operational days, you’ll repeat this process for the remaining entries in the legend.

- **To highlight the remaining element families:**
- 1. Click the Name Box arrow, and then click Operation_Dates to select all of the cells containing dates in the worksheet.
- 2. Click the Conditional Formatting button, point to Highlight Cells Rules, and then click Text That Contains to open the Text That Contains dialog box.
- 3. Click cell D4, click the with box, and then click Custom Format to open the Format Cells dialog box.
- 4. On the Fill tab, click the light gold color (the eighth color in the second row) in the Background Color palette, and then click the OK button in each dialog box. Days containing the text “school” have a light gold fill.
- 5. Repeat Steps 2 through 4, clicking cell E4 and selecting the light blue color (the fifth color in the second row) so that days containing the text “half” have a light blue fill.
- 6. Repeat Steps 2 through 4, clicking cell F4 and selecting the **medium green** color (the last color in the first row) so that days containing the text “full” have a medium green fill.
- 7. Select cell **A1** to deselect the range, and then reduce the zoom level to **60%** so you can see all five calendar tables. See Figure C-5.

### Figure C-5 Conditional format applied to the days of operation

![](img/bfb362756a85d7209eea121a5a434438_874_0.png)

Emma wants you to hide the text in the operation days to make the calendars easier to read. Instead of changing the font color to match the background color to hide the text, you’ll apply a custom format that prevents Excel from displaying a cell’s value by changing the format code to ;;; (three semicolons).

- **To hide the operation status in the calendars:**
- 1. Click the **Name Box** arrow, and then click **Operation_Dates** to select all of the calendar dates.
- 2. On the Home tab, in the Number group, click the **Dialog Box Launcher**. The Format Cells dialog box opens with the Number tab displayed.
- 3. In the Category box, click **Custom**, select the text in the Type box, type ;;; (three semicolons), and then click the **OK** button. All of the text strings in the calendar days are hidden.
- 4. Zoom the worksheet back to **120%**.

## Modifying a Conditional Formatting Rule

As with cell styles, you can modify a conditional formatting rule to change the look of cells formatted with that rule. Emma wants you to change the color of the half days to a light green fill color.
