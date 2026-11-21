
When you click cells to include in formulas with external references, Excel enters all of the required punctuation, including quotation marks.

If the workbook name or the worksheet name contains one or more spaces, you must enclose the entire workbook name and worksheet name in single quotation marks. For example, the following formula references cell B6 in the Summary worksheet of the Flint 2017.xlsx workbook:

```
='[Flint 2017.xlsx]Summary'!B6
```

When the source and destination workbooks are stored in the same folder, you need to include only the workbook name in the external reference. However, when the source and destination workbooks are located in different folders, the workbook reference must include the file's complete location (also called the path). For example, if the destination file is stored in C:\Rental Income and the source file is stored in C:\Rental Income\Local Data, the complete reference in the destination file would be:

```
='C:\Rental Income\Local Data\[Flint.xlsx]Summary'!B6
```

The single quotation marks start at the beginning of the path and end immediately before the exclamation mark.

## Decision Making: Understanding When to Link Workbooks

More than one person is usually involved in developing information that will be used in an organization's decision-making process. If each person has access to only part of the data, everyone's ability to see the whole picture and make good decisions is limited. Linking workbooks provides one way to pull together all of the data being compiled by different people or departments to support the decision-making process. When deciding whether to link workbooks, consider the following questions:

- Can separate workbooks have the same purpose and structure? With linked workbooks, each workbook can focus on a different store, branch office, or department with the same products or expenditure types and reporting periods (such as weekly, monthly, and quarterly).
- Is a large workbook too unwieldy to use? A large workbook can be divided into smaller workbooks for each quarter, division, or product and then linked to provide summary information.
- Can information from different workbooks be summarized? Linked workbooks provide a way to quickly and accurately consolidate information from multiple source workbooks, and the summary worksheet will always contain the most current information even when information is later updated.
- Are source workbooks continually updated? With linked workbooks, an outdated source workbook can be replaced and the destination workbook will then reflect the latest information.
- Will the source workbooks be available to the destination workbook? If the person who is working with the destination workbook cannot access the source workbooks, then the destination workbook cannot be updated.

If you can answer yes to these questions, then linked workbooks are the way to go. Creating linked workbooks can help you analyze data better, leading to better decision making. It also provides greater flexibility as data becomes more expansive and complex. However, keep in mind that workbooks with many links can take a long time to open and update.

## Navigating Multiple Workbooks

When you create external reference formulas, you’ll need to move between open workbooks. The Switch Windows button in the Window group on the View tab lists each open workbook so you can change which workbook is active. Another method is to click the Excel button on the taskbar and then click the thumbnail of the workbook you want to make active.

Timothy received workbooks from the Flint and Petosky managers that are similar to the one you helped prepare. These three rental income workbooks (named Petosky, Flint, and Jackson) contain the rental income for 2017. Timothy wants to create a company-wide workbook that summarizes the annual totals from each rental center workbook. You’ll combine the three rental center workbooks into one rental center summary workbook. First you need to open the workbooks that you want to reference. Then you’ll switch between them to make each Summary worksheet the active sheet in preparation for creating the external references.

### To open the regional workbooks and switch between them:

- 1. If you took a break after the previous session, make sure the Jackson workbook is open and the Summary worksheet is active.
- 2. Open the UC Totals workbook located in the **Excel6 > Module** folder included with your Data Files, and then save the workbook as **Urban Centers 2017** in the location specified by your instructor.
- 3. In the Documentation worksheet of the Urban Centers 2017 workbook, enter your name and the date.
- 4. Open the Petosky workbook located in the **Excel6 > Module** folder included with your Data Files, and then go to the **Summary** worksheet.
- 5. Open the Flint workbook located in the **Excel6 > Module** folder included with your Data Files, and then go to the **Summary** worksheet. All three location workbooks have the same active sheet.
- 6. On the ribbon, click the **View** tab.
- 7. In the Window group, click the **Switch Windows** button. A menu lists the names of all the workbooks that are currently open.
- 8. Click **Urban Centers 2017** to make that the active workbook, and then go to the **Summary** worksheet. The Summary worksheet is the active sheet in each workbook.

## Arranging Multiple Workbooks

Rather than continually switching between open workbooks, you can display all the open workbooks on your screen at the same time. This way, you can easily click among the open workbooks to create links as well as quickly compare the contents of worksheets in different workbooks. You can arrange workbooks in the following layouts:

- **Tiled**—divides the open workbooks evenly onto the screen
- **Horizontal**—divides the open workbooks into horizontal bands
- **Vertical**—divides the open workbooks into vertical bands
- **Cascade**—layers the open workbooks on the screen

The layout you select will depend on the contents being displayed and your purpose.

## Arranging Workbooks

- On the View tab, in the Window group, click the Arrange All button.
- Select the layout in which you want to arrange the open workbooks.
- When arranging multiple workbooks, uncheck the Windows of active workbook option. When arranging multiple worksheets within one workbook, check this option.
- Click the OK button.

Currently, the four workbooks are open, but only one is visible. You'll make all the workbooks visible by displaying the workbooks in the tiled arrangement.

### TIP

You can click the Windows of active workbook check box to tile the sheets in the current worksheet on the screen.

### To tile the open workbooks:

- 1. On the ribbon, click the View tab.
- 2. In the Window group, click the Arrange All button. The Arrange Windows dialog box opens so you can select the layout arrangement you want.
- 3. Click the Tiled option button, if necessary. The Tiled option will arrange the four workbooks evenly on the screen.
- 4. Click the OK button. The four open workbooks appear in a tiled layout.
- 5. Click in the Urban Centers 2017 workbook to make it the active workbook, if necessary. In the tiled layout, the active workbook contains the active cell.
- 6. In the Summary worksheet, click cell B6 to make it the active cell.

The ribbon appears in each window, taking up a lot of the workbook space. To see more of the worksheets, you will collapse the ribbon in each window to show only the ribbon tabs.

- 7. In each window, click the Collapse the Ribbon button in the lower-right corner of the ribbon (or press the Ctrl+F1 keys). Only the ribbon tabs are visible in each window. If the ribbon includes more tabs than can be displayed, a ribbon scroll button appears to the right of the last visible tab, which you can click to display the other tabs. See Figure 6-15.
