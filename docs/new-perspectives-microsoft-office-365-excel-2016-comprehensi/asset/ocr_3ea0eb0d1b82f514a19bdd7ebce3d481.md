| Registration Date | 10/1/2017 |
| :--- | :--- |
| Youth Name | Henry Boardman |
| Event | Zombietron Workshop |
| Grade | G5 |
| Shirt Size | L |
| Guardian | Sharon Boardman |
| Address | 3642 Washington Ave. |
| City State Zip | Rockport, IN 47635 |
| Telephone | 812-555-1234 |

+   7. Enter the following formulas for the transfer area in the specified cells using the defined names you created earlier:
+   a. Cell A40: =Guardian
+   b. Cell B40: =Telephone
+   c. Cell C40: =Youth_Name
+   d. Cell D40: =Event
+   e. Cell E40: =Grade
+   f. Cell F40: =Shirt_Size

+   8. Enter the following formulas in the specified cells to add information to the registration receipt:
+   a. Cell B27: =Guardian
+   b. Cell B28: =Street_Address
+   c. Cell B29: =City_State_Zip
+   d. Cell B30: =Telephone
+   e. Cell E25: =Registration_Date
+   f. Cell E27: =Youth_Name
+   g. Cell E28: =Event
+   h. Cell E29: =Grade
+   i. Cell E30: =Shirt_Size

9. Make sure that column E displays the date in the short date format and is wide enough to see the entire date.

10. In cell E36, enter a formula with a nested IF function. If the event is Hip-Hop Dance, the fee will be the value in cell B14; otherwise, if the event is Secret Agent Day, the fee will be the value in B15; otherwise, it will be the value in cell B16.

11. Unlock the input cells on the Receipt worksheet so that the user can enter data only in the range B3:B11.

12. Protect the Documentation and Registration Data worksheets so that the user cannot enter data. Do not use a password. The Receipt worksheet remains unprotected.

13. Add the Developer tab to the ribbon.

14. Save the workbook. If you have any trouble as you record the macros, you can close the workbook without saving, open the workbook that you saved, and start with Step 15.

+   15. Create a macro named PDFEvent with Ctrl+e as the shortcut key. Store the macro in the current workbook. Type Created 12/7/2017. Save receipt area, range A18:F37, as a PDF file. as the description. Record the following steps to create the PDFEvent macro:
+   a. Make the Receipt worksheet the active sheet.
+   b. Select the range A18:F37, and then set the selected range as the print area.
+   c. Open the Page Setup dialog box. On the Margins tab make sure that the print area is centered horizontally on the page.