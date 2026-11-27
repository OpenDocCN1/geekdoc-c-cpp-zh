
Another key aspect of its success was its inclusion in the Microsoft Office software package. This meant that users would generally have access to Excel without having to purchase additional software, such as was the case with Lotus 1-2-3. Further, it allowed users to link Excel to other Windows software like Word and PowerPoint with VBA as the common macro language.

From the late 1970s through the 1990s, there were a series of lawsuits in the computer technology and software areas, and these included spreadsheet software. Also, the careers and movements of the key people are fascinating to follow. Some will say that, since the mid-1990s, the development of the spreadsheet has been stymied by the lack of competition. There were “buggy features” in Excel 5.0 that persist today. But, over a 20-year dynamic period, we now are used to spreadsheets and Excel as synonymous descriptors. The history of spreadsheets is an interesting one, and there are many sources available on the Internet if you wish to read further.

## 1.2 NAVIGATING THE SPREADSHEET

The initial display screen of the Excel spreadsheet program is shown in Figure 1.4. This view has not changed significantly with recent versions of Excel. The version shown is 2205 from the Office 365 software package running on Windows 10. It is difficult to predict the future, but for now, we don’t believe this will change drastically in upcoming versions.

Key elements of the spreadsheet display are noted in the figure. The major regions of the display from the top on down are as follows:

- **Title bar**: Includes quick launch commands, workbook file name, search box, and window controls.
- **Menu**: These selections open different segments of the Ribbon below. All the menu items here, for example those having to do with Aspen, may not appear on your display.
- **Ribbon**: Contains groups of commands for the menu tab selected. Depending on screen size and resolution, this display may be abbreviated.
- **Formula bar**: Includes the Name Box and the Insert Function command icon.
- **Column indicators**: Columns A through O displayed here. Extends out to XFD.
- **Row indicators**: Along the left side. Rows 1 through 17 displayed here. Extends down to 1048576 (2^20).
- **Main spreadsheet**: The number of cells visible will depend on screen size, resolution, and the zoom setting.
- **Sheet tabs and sliders**: Initially, there is one sheet. Sliders allow manual movement on larger spreadsheets.
- **Status bar and zoom control**: Status bar shows entry mode: Ready, Enter, Edit, Point, and whether a macro is recording or not.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_27_0.png)

FIGURE 1.4 Excel initial window.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_28_0.png)

FIGURE 1.5 Different cursor personalities.

The early version, Excel 5.0, included 16 worksheets by default. All of these were rarely needed, so many users just left them unused. It was possible to make an adjustment in the number of initial worksheets via the File ➤ Options ➤ General menu selection. Later versions of Excel reduced the default number to three and finally to one. It is easy to add worksheets as needed using the plus icon to the right of the sheet tabs.

As you move the cursor around the Excel window, it takes on multiple personalities. Figure 1.5 illustrates these. You should exercise the cursor to identify all of them.

Cells are identified by their column letter and row number, as in B2. This is called the cell address. As we will understand in Chapter 3, it is also referred to as a relative address. There is an alternate, legacy method for identifying cells called R1C1. This mode relates more closely to mathematical array subscripting. Cell B2 is also referenced as R2C2. Although this method is rarely used today, it is available via File ➤ Options ➤ Formulas ➤ Working with formulas ➤ R1C1 reference style. This legacy method impacts the naming of cells, as we will see in Chapter 3.

To explore navigation on the spreadsheet, we will enter a few numbers into adjacent cells. These are shown in Figure 1.6. A similar set of numbers will do.

| | A | B | C | D | E |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | 6.49 | 8.37 | 0.46 | 2.67 |
| 3 | | 0.38 | 9.83 | 1.95 | 4.61 |
| 4 | | 3.33 | 0.72 | 1.95 | 0.9 |
| 5 | | 2.66 | 6.99 | 3.85 | 2.79 |
| 6 | | 5.4 | 0.25 | 9.65 | 8.53 |
| 7 | | 8.85 | 7.32 | 7.79 | 1.32 |
| 8 | | 3.14 | 3.77 | 8.63 | 3.87 |
| 9 | | | | | |

FIGURE 1.6 Spreadsheet with cells filled with numbers.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_29_0.png)

FIGURE 1.7 Moving the selection/ActiveCell to a cell within view.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_29_1.png)

FIGURE 1.8 Two methods to select cells that are out of view.

The easiest way to select any cell within view is to click on the cell. Alternatively, one can use the arrow keys to move to the cell. These options are shown in Figure 1.7.

When you need to select a cell that is not in view, there are several options. If it is close by, you can use the PageDown key (and PageUp, if you go too far) to move vertically. You can also use the vertical and horizontal sliders. If you know the cell location, and if it is perhaps far from your current location, you can type the cell address into the Name Box or use the GoTo command via the F5 key. Figure 1.8 illustrates these options. To return quickly to the A1 cell, you can press the Ctrl-Home key combination.

### 1.2.1 CELL JUMPS AND SELECTIONS

The next navigational skills have to do with jumps and selections. By jumps, we mean moving quickly through a range of cells, either within a block of filled cells or from a blank cell. There are two common techniques:

- 1. Ctrl-Arrow: Hold down the Ctrl key and press an arrow key for the direction desired
- 2. Cell boundary: Double-click on the boundary of a cell in the direction desired

These are not quite equivalent, and we will illustrate with various examples.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_30_0.png)

FIGURE 1.9 Ctrl-Arrow jumps to the spreadsheet extremes from the Home cell (A1).

From the Home cell (A1) with empty row 1 and column A, we can use Ctrl→ and Ctrl↓ to jump to the extremes of the spreadsheet. This is illustrated in Figure 1.9. Column XFD corresponds to the 16,384 or 2^14, and Row 1,048,576 corresponds to 2^20. This allows us to calculate the total number of cells on a worksheet, 2^34 or 17,179,869,184 cells. If numbers were stored in every cell that would require eight bytes per cell, and the total memory required would be 137,438,953,472 bytes, or 128 GB, exceeding most computers' capacity. Alternately, when we double-click a boundary of the Home cell, nothing happens.

If we select cell B2 and press Ctrl↓, the selection jumps to cell B8, the last filled cell in the block. Also, if we double-click the lower boundary of cell B2, the same thing happens. So, the two methods are equivalent here. Similarly, with B2 selection, pressing Ctrl→ will cause the selection to jump to E2 and likewise by double-clicking the right boundary of the cell. These jumps can be easily reversed. Perhaps an obvious question is why jumps for cells that are within view on the spreadsheet. Of course, these are not needed as we can simply click on the desired cell. The value of these techniques comes to the fore when we are dealing with large blocks of filled cells, perhaps 100s to 1,000s of rows or columns.

A question might arise as to which of the jump techniques is preferable. The answer to this may be to consider where your hands are when you want to initiate a jump. If they are on the keyboard, the Ctrl-Arrow method may be better. If you have a hand on a mouse or a finger on a touchpad, the double-click technique may be preferable.

When a jump starts on a blank cell and encounters a filled cell, the personalities of the two methods vary. Figure 1.10 illustrates this.

In contrast to a jump, a selection expands a single selected ActiveCell into a range of cells, perhaps a column, row, or block range(s). The first and simplest method is to adjoin the use of the Shift key with the jump methods above, either

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_30_1.png)

FIGURE 1.10 Jumps from a blank cell toward a filled cell.
