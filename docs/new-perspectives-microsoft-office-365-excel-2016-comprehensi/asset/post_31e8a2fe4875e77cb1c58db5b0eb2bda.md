
## Session 6.1 Visual Overview:

Anything you do in the active sheet—such as entering formulas, adding labels, and formatting—is automatically done to all sheets in the worksheet group, saving you time and ensuring consistency.

When worksheets are grouped, the workbook is in group-editing mode and “[Group]” appears in the title bar.

You can click any tab outside the worksheet group to exit group-editing mode. In this case, clicking the Documentation sheet tab ungroups the worksheets.

A worksheet group is a collection of two or more selected worksheets. This worksheet group includes four worksheets.

The name of the active sheet in the worksheet group is in bold and a different color. In this worksheet group, Quarter 1 is the active sheet.

A worksheet group can contain adjacent or nonadjacent worksheets. This worksheet group contains adjacent worksheets.

## Worksheet Groups and 3-D References

A 3-D reference is a reference to the same cell or range in multiple worksheets in the same workbook. This 3-D reference refers to cell E10 in Quarter 1:Quarter 4 worksheets.

When two or more worksheets have identical row and column layouts, as the quarterly worksheets in this workbook do, you can enter formulas with 3-D references to summarize those worksheets in another worksheet.

| | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| 1 | | Reveries Urban Centers – Rental Income Data | | | | | |
| 2 | | Jackson Totals | | | | | |
| 3 | Fiscal Year - 2017 | | | | | | |
| 5 | | Quarter 1 | Quarter 2 | Quarter 3 | Quarter 4 | Total | |
| 6 | Child Care Centers | $ 16,388 | $ 15,376 | $ 11,426 | $ 14,076 | $ 57,266 | |
| 7 | Music Practice | 11,138 | 11,388 | 9,101 | 9,626 | $ 41,253 | |
| 8 | Medical Centers | 13,513 | 13,125 | 15,076 | 14,738 | $ 56,452 | |
| 9 | Religious Centers | 1,463 | 1,675 | 1,963 | 1,838 | $ 6,939 | |
| 10 | Miscellaneous | 3,813 | 4,063 | 3,563 | 4,313 | $ 15,752 | |
| 11 | Retail | 5,451 | 5,188 | 5,713 | 5,725 | $ 22,077 | |
| 12 | Total | 51,766 | $ 50,815 | $ 46,842 | $ 50,316 | $ 199,739 | |

Single quotation marks surround a sheet name that includes spaces, as the Quarter 1 worksheet does in this formula.

Formulas can also reference cells and ranges in other worksheets. This formula in cell E8 refers to cell E6 in the Quarter 1 worksheet.

The Summary worksheet uses 3-D references to summarize data from four worksheets—Quarter 1, Quarter 2, Quarter 3, and Quarter 4.

The result displayed in cell F10 is the sum of values in cell E10 of the Quarter 1, Quarter 2, Quarter 3, and Quarter 4 worksheets.

## Grouping Worksheets

Workbook data is often placed in several worksheets. Using multiple worksheets makes it easier to group and summarize data. For example, a company such as Reveries Urban Centers with locations in different cities within a geographic region can place income information for each site in a separate worksheet. Rather than scrolling through one large and complex worksheet that contains data for all locations, users can access collection information for a specific location simply by clicking a sheet tab in the workbook.

Using multiple worksheets enables you to place summarized data first. Managers interested only in an overall picture can view the first worksheet of summary data without looking at the details available in the other worksheets. Others, of course, might want to view the supporting data in the individual worksheets that follow the summary worksheet. In the case of Reveries Urban Centers, Timothy used separate worksheets to summarize the rental income from the Jackson location for each quarter of the 2017 fiscal year.

You will open Timothy's workbook and review the current information.

- To open and review the Reveries Urban Centers workbook:
- 1. Open the Michigan workbook located in the Excel > Module folder included with your Data Files, and then save the document as Jackson in the location specified by your instructor.
- 2. In the Documentation worksheet, enter your name and the date.
- 3. Go to the Quarter 1 worksheet, and then view the rental income in Jackson for the first quarter of the year. See Figure 6-1.

### Figure 6-1 Quarter 1 worksheet for Jackson rental center

| | A | B | C | D | E |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 3 | Reveries Urban Centers - Rental Income Data | | | | |
| 4 | Jackson | | | | |
| 5 | Quarter 1 | | | | |
| 6 | | January | February | March | |
| 7 | Child Care Centers | 6325 | 5250 | 4813 | |
| 8 | Music Practice | 5375 | 3200 | 2563 | |
| 9 | Medical Centers | 3775 | 4813 | 5025 | |
| 10 | Religious Centers | 438 | 625 | 400 | |
| 11 | Miscellaneous | 1250 | 1313 | 1250 | |
| 12 | Retail | 1563 | 2188 | 1700 | |

- 4. Review the Quarter 2, Quarter 3, and Quarter 4 worksheets. The layout for all four worksheets is identical.

Timothy didn't enter any formulas in the workbook. You need to enter formulas to calculate the total rental income for each column (columns B through D) and each row (rows 6 through 11) in all four worksheets. Rather than retyping the formulas in each worksheet, you can enter them all at once by creating a worksheet group. A worksheet group, like a range, can contain adjacent or nonadjacent worksheets. In group-editing mode, most editing tasks that you complete in the active worksheet also affect the other worksheets in the group. By forming a worksheet group, you can:

- Enter or edit data and formulas. Changes made to content in the active worksheet are also made in the same cells in all the worksheets in the group. You can also use the Find and Replace commands with a worksheet group.
- Apply formatting. Changes made to formatting in the active worksheet are also made to all the worksheets in the group, including changing row heights or column widths and applying conditional formatting.
- Insert or delete rows and columns. Changes made to the worksheet structure in the active worksheet are also made to all the worksheets in the group.
- Set the page layout options. Changes made to the page layout settings in one worksheet also apply to all the worksheets in the group, such as changing the orientation, scaling to fit, and inserting headers and footers.
- Apply view options. Changes made to the worksheet view such as zooming, showing and hiding worksheets, and so forth are also made to all the worksheets in the group.
- Print all the worksheets. You can print all of the worksheets in the worksheet group at the same time.

Worksheet groups save you time and help improve consistency among the worksheets because you can perform an action once, yet affect multiple worksheets.

## Grouping and Ungrouping Worksheets

- To select an adjacent group, click the sheet tab of the first worksheet in the group, press and hold the Shift key, click the sheet tab of the last worksheet in the group, and then release the Shift key.
- To select a nonadjacent group, click the sheet tab of one worksheet in the group, press and hold the Ctrl key, click the sheet tabs of the remaining worksheets in the group, and then release the Ctrl key.
- To ungroup the worksheets, click the sheet tab of a worksheet that is not in the group (or right-click the sheet tab of one worksheet in the group, and then click Ungroup Sheets on the shortcut menu).

In the Jackson workbook, you'll group an adjacent range of worksheets—the Quarter 1 worksheet through the Quarter 4 worksheet.

### To group the quarterly worksheets:

- 1. Click the Quarter 1 sheet tab to make the worksheet active. This is the first worksheet you want to include in the group.
- 2. Press and hold the Shift key, and then click the Quarter 4 sheet tab. This is the last worksheet you want to include in the group.
- 3. Release the Shift key. The four selected sheet tabs are white, the green border extends across the bottom of the four selected sheet tabs, and the sheet tab labels—Quarter 1 through Quarter 4—are in bold, indicating they are all selected. The text “(Group)” appears in the title bar to remind you that a worksheet group is selected in the workbook. See Figure 6-2.

If you cannot see the sheet tab of a worksheet you want to include in a group, use the sheet tab scroll buttons to display it.
