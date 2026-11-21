
## Figure 7-36 Edited Macro

![](img/bfb362756a85d7209eea121a5a434438_478_0.png)

- 3. On the menu bar, click **File**, and then click **Close and Return to Microsoft Excel** (or press the **Alt+Q** keys). The Visual Basic Editor closes, and the Winter Activities workbook is displayed.

Stephen wants you to test the macro. You’ll check to see whether cell B3 is the active cell once the macro has run.

## To test the edited PDFReceipt macro:

- 1. Press the **Ctrl+R** keys. The PDFReceipt macro runs.

Trouble? If a Microsoft Visual Basic message box appears with a run-time error, click the **End** button, click the **Macros** button, click **PDFReceipt** in the Macro name box, and then click the **Edit** button. In the Code window, find the line you edited (one line above **End Sub**), and then change it to `Range("B3").Select`. On the menu bar, click **File**, and then click **Close and Return to Microsoft Excel**.

- 2. Close your PDF reader. Cell B3 is the active cell in the Receipt worksheet.

## Creating Macro Buttons

Another way to run a macro is to assign it to a button placed directly in the worksheet. A macro button is often a better way to run a macro than shortcut keys. Clicking a button (with a descriptive label) is often more intuitive and simpler for users than trying to remember different combinations of keystrokes.

## Creating a Macro Button

- On the Developer tab, in the Controls group, click the Insert button.
- In the Form Controls section, click the Button (Form Control) button.
- Click the worksheet where you want the macro button to be located, drag the pointer until the button is the size and shape you want, and then release the mouse button.
- In the Assign Macro dialog box, select the macro you want to assign to the button.
- With the button still selected, type a new label.

Stephen wants you to add two macro buttons to the Receipt worksheet—one for each of the macros you’ve created. You will create the macro buttons in the blank range A14:A16 so they don’t cover any existing data.

## To insert a macro button in the worksheet:

- 1. Scroll until the range A14:A16 of the Receipt worksheet is completely visible.
- 2. On the Developer tab, in the Controls group, click the **Insert** button. The Form Controls appear, with a variety of objects that can be placed in the worksheet. You’ll insert the Button form control. See Figure 7-37.
- 3. In the Form Controls section, click the **Button (Form Control)** button, and then point to cell A14. The pointer changes to a crosshair.
- 4. Click and drag the pointer over the range A14:A16, and then release the mouse button. The Assign Macro dialog box opens with the button’s default name in the Macro name box. See Figure 7-38.

## Figure 7-37 Form Controls

![](img/bfb362756a85d7209eea121a5a434438_479_0.png)

Trouble? If the Insert button is unavailable, the worksheet is protected. Click the Review tab. In the Changes group, click the Unprotect Sheet button to unprotect the Receipt worksheet, and then repeat Step 2.

## Figure 7-38 Assign Macro dialog box

![](img/bfb362756a85d7209eea121a5a434438_480_0.png)

From the Assign Macro dialog box, you can assign a macro to the button. After you assign a macro to the button, the button appears with a default label. You can change the default label to a descriptive one that will indicate which macro will run when the button is clicked. Stephen wants you to assign the PDFReceipt macro to this new button and then rename the button with a label that reflects the PDFReceipt macro.

### To assign the PDFReceipt macro to the new button:

- 1. In the Macro name box, click PDFReceipt.
- 2. Click the OK button. The PDFReceipt macro is assigned to the selected button.
- 3. With the sizing handles still displayed around the button, type Create PDF Receipt (do not press the Enter key). The new label replaces the default label. Trouble? If no sizing handles appear around the button, the button is not selected. Right-click the button, click Edit Text to place the insertion point within the button, and then repeat Step 3. Trouble? If a new line appeared in the button, you pressed the Enter key after entering the label. Press the Backspace key to delete the line, and then continue with Step 4.
- 4. Click any cell in the worksheet to deselect the macro button.

At this point, if you click the Create PDF Receipt button, the PDFReceipt macro will run. Before you test the Create PDF Receipt button, you will add the other button.

## To add a Transfer Data macro button to the Receipt worksheet:

- 1. On the Developer tab, in the Controls group, click the Insert button, and then click the Button (Form Control) button.
- 2. Drag the pointer over the range B14:B16.
- 3. In the Assign Macro dialog box, click TransferData in the Macro name box, and then click the OK button.
- 4. Type Transfer Data as the button label, and then click any cell in the worksheet to deselect the button. See Figure 7-39.

> To move or resize a macro button, right-click it, press the Esc key, and then drag a sizing handle or the selection box.

## Figure 7-39 Macro buttons on the Receipt worksheet

![](img/bfb362756a85d7209eea121a5a434438_481_0.png)

> macro buttons added to the worksheet

Trouble? If the macro buttons on your screen do not match the size and location of the buttons shown in the figure, right-click a button to select it, press the Esc key to close the shortcut menu, and then resize or reposition the button on the worksheet as needed.

You have completed the application, so you will reset worksheet protection.

- 5. On the ribbon, click the Review tab.
- 6. In the Changes group, click the Protect Sheet button. The Protect Sheet dialog box opens.
- 7. Click the OK button to turn on worksheet protection.

You have completed the Create PDF Receipt and Transfer Data macro buttons.

## Creating a Macro Button with Pictures or Shapes

You are not restricted to using the control buttons on the Developer tab for macro buttons. A macro can also be assigned to a picture or shape. For example, sometimes you might want to assign to an arrow a macro that takes you to another worksheet.

- 1. On the Insert tab, in the Illustrations group, click the button for the picture, online picture, or shape you want to use for a macro button.
- 2. Drag the pointer over the range where you want to insert the picture or shape on the worksheet.
- 3. Resize and position the picture or shape as needed.
- 4. Right-click the picture or shape, and then click Edit Text on the shortcut menu to add a name to the button.
- 5. Change the style, fill, and outline of the picture or shape as needed.
- 6. Right-click the picture or shape, and then click Assign Macro on the shortcut menu. The Assign Macro dialog box opens.
- 7. In the Macro name box, select the macro you want to assign to the button, and then click the OK button.

No matter what picture or shape you use for the macro button, the macro runs when the button is clicked.

Stephen has a new activity registration to add to the worksheet. You'll enter this data and then test the Create PDF Receipt and TransferData macro buttons.

## To test the macro buttons:

- 1. In the range B3:B12, enter the following subscriber order:
    - 12/4/2017
    - Dakota Thompson
    - Kids Game Night
    - G6
    - M
    - Yes
    - Rosie Thompson
    - 1231 Main St.
    - Rockport, IN 47635
    - 812-555-8848
- 2. Click the Create PDF Receipt button to save the current receipt as a PDF file. See Figure 7-40.

## Figure 7-40 PDF file created from the PDFReceipt macro

![](img/bfb362756a85d7209eea121a5a434438_483_0.png)

- 3. Close your PDF reader to return to the Receipt worksheet.

- 4. Click the Transfer Data button to transfer data to the Registration Data worksheet. Excel inserts the new transaction in the table.

- 5. Go to the Registration Data worksheet and make sure the data was transferred. See Figure 7-41.

## Figure 7-41 Data transferred to the Registration Data worksheet with the TransferData macro

![](img/bfb362756a85d7209eea121a5a434438_483_1.png)

The macro buttons make it simpler to create the receipt and transfer the data from the Receipt worksheet into the Registration Data worksheet.
