
## Moving or Copying a Cell or Range

- Select the cell or range you want to move or copy.
- Move the pointer over the border of the selection until the pointer changes shape.
- To move the range, click the border and drag the selection to a new location (or to copy the range, hold down the Ctrl key and drag the selection to a new location).
- Select the cell or range you want to move or copy.
- On the Home tab, in the Clipboard group, click the Cut or Copy button (or right-click the selection, and then click Cut or Copy on the shortcut menu, or press the Ctrl+X or Ctrl+C keys).
- Select the cell or the upper-left cell of the range where you want to paste the content.
- In the Clipboard group, click the Paste button (or right-click the selection and then click Paste on the shortcut menu, or press the Ctrl+V keys).

Peter wants the subtotal, tax, handling, and total values in the range G18:H21 moved down one row to the range G19:H22 to set those calculations off from the list of items in the customer order. You will use the drag-and-drop method to move the range.

### To drag and drop the range G18:H21:

- Select the range G18:H21. These are the cells you want to move.
- Point to the bottom border of the selected range so that the pointer changes to [icon].
- Press and hold the mouse button to change the pointer to [icon], and then drag the selection down one row. Do not release the mouse button. A ScreenTip appears, indicating that the new range of the selected cells will be G19:H22. A dark green border also appears around the new range. See Figure 1-28.

![](img/bfb362756a85d7209eea121a5a434438_74_0.png)

- Make sure the ScreenTip displays the range G19:H22, and then release the mouse button. The selected cells move to their new location.

Some people find dragging and dropping a selected cell range difficult and awkward, particularly if the selected range is large or needs to move a long distance in the worksheet. In those situations, it is often more efficient to cut or copy and paste the cell contents. Cutting moves the selected content, whereas copying duplicates the selected content in the new location.

Peter wants the worksheet to include a summary of the customer order starting in row 3. You will cut the customer contact information and the item listing from range A3:A22 and paste it into range A9:H28, freeing up space for the order information.

### To cut and paste the customer contact information:

- Click cell A3 to select it.
- Press the Ctrl+Shift+End keys to extend the selection to the last cell in the lower-right corner of the worksheet (cell H22).
- On the Home tab, in the Clipboard group, click the Cut button (or press the Ctrl+X keys). The range is surrounded by a moving border, indicating that it has been cut.
- Click cell A9 to select it. This is the upper-left corner of the range where you want to paste the range that you cut.
- In the Clipboard group, click the Paste button (or press the Ctrl+V keys). The range A3:H22 was pasted into the range A9:H28. Note that the cell references in the formulas were automatically updated to reflect the new location of those cells in the worksheet.

## Using the COUNT Function

Sometimes you will want to know how many unique items are included in a range, such as the number of different items in the customer order. To calculate that value, you use the COUNT function

```
=COUNT( range )
```

where range is the range of cells containing numeric values to be counted. Note that any cell in the range containing a non-numeric value is not counted in the final tally.

You will include the count of the number of different items from the order in the summary information. The summary will also display the order ID (a unique number assigned by Game Card to identify the order), the shipping date, and the type of delivery (overnight, two-day, or standard) in the free-up space at the top of the worksheet. In addition, Peter wants the total charge for the order to be displayed with the order summary so that he does not have to scroll to the bottom of the worksheet to find that value.

![](img/bfb362756a85d7209eea121a5a434438_75_0.png)

### To add the order summary:

- Click cell A3, type Order ID as the label, press the Tab key, type C10489 in cell B3, and then press the Enter key. The order ID is entered, and cell A4 is the active cell.
- Type Shipping Date as the label in cell A4, press the Tab key, type 4/3/2017 in cell B4, and then press the Enter key. The shipping date is entered, and cell A5 is the active cell.
- Type Delivery as the label in cell A5, press the Tab key, type standard in cell B5, and then press the Enter key. The delivery type is entered, and cell A6 is the active cell.
- Type **Items Ordered** as the label in cell A6, and then press the **Tab** key. Cell B6 is the active cell. Now you will enter the COUNT function to determine the number of different items ordered.
- In cell B6, type **=COUNT(** to begin the function.
- With the insertion point still blinking in cell B6, select the range **G19:G23**. The range reference is entered as the argument for the COUNT function.
- Type **)** to complete the function, and then press the **Enter** key. Cell B6 displays the value 5, indicating that five items were ordered by Leslie Ritter. Cell A7 is the active cell.
- Type **Total Charge** as the label in cell A7, and then press the **Tab** key to make cell B7 the active cell.
- Type **=** to start the formula, and then click cell **H28** to enter its cell reference in the formula in cell B7. The formula you created, =H28, tells Excel to display the contents of cell H28 in the current cell.
- Press the **Enter** key to complete the formula. The total charge of $213.25 appears in cell B7. See Figure 1-29.

### Figure 1-29 Customer order summary

![](img/bfb362756a85d7209eea121a5a434438_76_0.png)

## Inserting a Column or Row

You can insert a new column or row anywhere within a worksheet. When you insert a new column, the existing columns are shifted to the right, and the new column has the same width as the column directly to its left. When you insert a new row, the existing rows are shifted down, and the new row has the same height as the row above it. Because inserting a new row or column moves the location of the other cells in the worksheet, any cell references in a formula or function are updated to reflect the new layout.

## Inserting or Deleting a Column or Row

### To insert a column or row:

- Select the column(s) or row(s) where you want to insert the new column(s) or row(s). Excel will insert the same number of columns or rows as you select to the left of the selected columns or above the selected rows.
- On the Home tab, in the Cells group, click the Insert button (or right-click a column or row heading or selected column and row headings, and then click Insert on the shortcut menu; or press the Ctrl+Shift++ keys).

### To delete a column or row:

- Select the column(s) or row(s) you want to delete.
- On the Home tab, in the Cells group, click the Delete button (or right-click a column or row heading or selected column and row headings, and then click Delete on the shortcut menu; or press the Ctrl+- keys).

Peter informs you that the customer order report for Leslie Ritter is missing an item. You need to insert a new row directly above the entry for the Trivia Connection game in which you'll write the details of the missing item.

### To insert a row for the missing order item:

> You can insert multiple columns or rows by selecting that number of column or row headings, and then clicking the Insert button or pressing the Ctrl+Shift++ keys.

- Click the row 21 heading to select the entire row.
- On the Home tab, in the Cells group, click the Insert button (or press the Ctrl+Shift++ keys). A new row is inserted below row 20 and becomes the new row 21.
- Enter SU25 in cell A21, enter Supplies in cell B21, enter Drebeck Brothers in cell C21, enter Miniatures Set (12) in cell D21, leave cell E21 blank, enter $23.55 in cell F21, and then enter 2 in cell G21.
- Click cell H20 to select the cell with the formula for calculating the item charge, and then press the Ctrl+C keys to copy the formula in that cell.
- Click cell H21 to select the cell where you want to insert the formula, and then press the Ctrl+V keys to paste the formula into the cell.
- Click cell H26. See Figure 1-30.
