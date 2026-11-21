
Timothy realizes that the Jackson workbook needs a second correction. In Quarter 4, the total rental income for Retail in December was $1,925 not $1,875 as currently entered in the Jackson workbook. He asks you to increase the rental income for Retail in December by $50. As a result, the totals in the Summary worksheet in the Jackson workbook and the rental income in the Urban Centers 2017 workbook will both increase by $50. You'll edit the source file, the Jackson workbook, while the destination file is closed.

### To update the source workbook with the destination file closed:

- 1. Close the Petosky, Flint, and Urban Centers 2017 workbooks. The Jackson workbook remains open.
- 2. In the Jackson workbook, go to the Quarter 4 worksheet.
- 3. In cell D11, enter 1,925. The rental income from Retail in Quarter 4 increases to $5,725.
- 4. Go to the Summary worksheet. The rental income from Retail for Quarter 4 (cell E11) is $7,525, the rental income from Retail for Quarter 4 (cell F11) is $22,077, the total rental income for Quarter 4 (cell E12) is $50,316, and the total rental income in 2017 (cell F12) is $199,739. See Figure 6-22.

Figure 6-22 Revised Retail rental income for Quarter 4 in the Jackson workbook

| | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| 1 | Reveries Urban Centers - Rental Income Data | | | | | | |
| 2 | Jackson Totals | | | | | | |
| 3 | Fiscal Year - 2017 | | | | | | |
| 4 | | | | | | | |
| 5 | | Quarter 1 | Quarter 2 | Quarter 3 | Quarter 4 | Totals | |
| 6 | Child Care Centers | $ 16,388 | $ 15,376 | $ 11,426 | $ 14,076 | $ 57,266 | |
| 7 | Music Practice | 11,138 | 11,388 | 9,101 | 9,626 | 41,253 | |
| 8 | Medical Centers | 13,513 | 13,125 | 15,076 | 14,788 | 56,502 | |
| 9 | Religious Centers | 1,463 | 1,675 | 1,596 | 1,838 | 6,572 | |
| 10 | Fitness Centers | 3,833 | 4,089 | 3,563 | 3,987 | 15,472 | |
| 11 | Miscellaneous | 5,451 | 5,188 | 5,713 | 5,725 | 22,077 | |
| 12 | Totals | $ 51,766 | $ 50,815 | $ 46,842 | $ 50,316 | $ 199,739 | |

- 5. Save the Jackson workbook, and then close it.

Now you'll open the destination file (the Urban Centers 2017 workbook). The rental income from the source workbooks won't be updated until you specify that it should. When the destination file is open and the source files are closed, the complete file path is included as part of the external reference formula that appears in the formula bar.

### To open and update the destination workbook:

- 1. Open the **Urban Centers 2017** workbook, and then go to the **Summary** worksheet, if necessary. The value in cell E11 has _not_ changed; it is still 19,080. A dialog box appears, indicating that the workbook contains links to one or more external sources that could be unsafe. See Figure 6-23.

![](img/bfb362756a85d7209eea121a5a434438_397_0.png)

TROUBLE? If the Message Bar appears below the ribbon with "SECURITY WARNING Automatic update of links has been disabled," click the Enable Content button. The values in the destination workbook are updated. Continue with Step 3.

You want the current values in the source files to appear in the destination workbook.

- 2. In the dialog box, click the **Update** button. The values in the destination file are updated. The total rental income from Retail in Quarter 4, shown in cell E11 of the Urban Centers 2017 workbook, increased to 19,130, the rental income from Retail for 2017 (cell F11) is $74,562, the total Quarter 4 rental income (cell E12) is $153,971, and the grand total of all rental income in 2017 (cell F12) increased to $613,094.

- 3. Click cell E11, and then look at the complete file path for each external reference in the formula. The full path appears because the source workbooks are closed. Note that the path you see will match the location where you save your workbooks.

- 4. Save the workbook.

### Managing Links

When workbooks are linked, the Edit Links dialog box provides ways to manage the links. You can review the status of the links and update the data in the files. You can repair **broken links**, which are references to files that have been moved since the link was created. Broken links appear in the dialog box as having an unknown status. You can also open the source file and break the links, which converts all external reference formulas to their most recent values.

After the fiscal year audit is completed and the source workbooks are final, Timothy will archive the summary workbook and move the files to an off-site storage location as part of his year-end backup process. You will save a copy of the Urban Centers 2017 workbook and then break the links to the source files in the copy.

### To save a copy of the Urban Centers 2017 workbook and open the Edit Links dialog box:

- 1. Save the Urban Centers 2017 workbook as Urban Centers Audited 2018 in the location specified by your instructor. The Urban Centers 2017 workbook closes, and the Urban Centers Audited 2018 workbook remains open.
- 2. On the ribbon, click the Data tab.
- 3. In the Connections group, click the Edit Links button. The Edit Links dialog box opens. Note that the path you see for source files will match the location where you save your workbooks. See Figure 6-24.

Figure 6-24 Edit Links dialog box

![](img/bfb362756a85d7209eea121a5a434438_398_0.png)

The Edit Links dialog box lists all of the files to which the destination workbook is linked so that you can update, change, open, or remove the links. You can see that the destination workbook—Urban Centers Audited 2018—has links to the Flint, Jackson, and Petosky workbooks. The dialog box shows the following information about each link:

- Source—indicates the file to which the link points. The Urban Centers Audited 2018 workbook contains three links pointing to the Flint.xlsx, Jackson.xlsx, and Petosky.xlsx workbooks.
- Type—identifies the type of each source file. In this case, the type is an Excel workbook, but it could also be a Word document, a PowerPoint presentation, or some other type of file.
- Update—specifies the way values are updated from the source file. The letter A indicates the link is updated automatically when you open the workbook or when both the source and destination files are open simultaneously. The letter M indicates the link must be updated manually by the user, which is useful when you want to see the older data values before updating to the new data. To manually update the link and see the new data values, click the Update Values button.
- Status—shows whether values successfully accessed the link and updated the values from the source document (status is OK), or Excel has not attempted to update the links in this session (status is Unknown). The status of the three links in the Urban Centers Audited 2018 workbook is Unknown.

Timothy wants you to break the links so that the Urban Centers Audited 2018 workbook contains only the updated values (and is no longer affected by changes in the source files). Then he wants you to save the Urban Centers Audited 2018 workbook for him to archive. This allows Timothy to store a “snapshot” of the data at the end of the fiscal year.

**TIP**
You cannot undo the break link action. To restore the links, you must reenter the external reference formulas.

### To convert all external reference formulas to their current values:

- 1. In the Edit Links dialog box, click the Break Link button. A dialog box opens, alerting you that breaking links in the workbook permanently converts formulas and external references to their existing values.
- 2. Click the Break Links button. No links appear in the Edit Links dialog box.
- 3. Click the Close button. The Urban Centers Audited 2018 workbook now contains values instead of formulas with external references.
- 4. Select cell B6. The value $44,263 appears in the cell and the formula bar; the link (the external reference formula) was replaced with the data value. All of the cells in the range B6:E11 contain values rather than external reference formulas.
- 5. Save the Urban Centers Audited 2018 workbook, and then close it. The Urban Centers 2017 workbook contains external reference formulas, and the Urban Centers Audited 2018 workbook contains current values.

In this session, you worked with multiple worksheets and workbooks, summarizing data and linking workbooks. This ensures that the data in the summary workbook is accurate and remains updated with the latest data in the source files. In the next session, you will create templates and hyperlinks.

## Session 6.2 Quick Check

- 1. What is the external reference to the range B6:F6 in the Grades worksheet in the Grade Book workbook located in the Course folder on drive D?
- 2. What is a source file?
- 3. What is a destination file?
- 4. What are the layouts that you can use to arrange multiple workbooks?
- 5. How are linked workbooks updated when both the destination and source files are open?
- 6. How are linked workbooks updated when the source file is changed and the destination file is closed?
- 7. How would you determine what workbooks a destination file is linked to?
- 8. What happens to an external reference formula in a cell after you break the links in the worksheet?
