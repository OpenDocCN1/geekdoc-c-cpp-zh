# 6.1.4 Installing Delete Line as an edit command

In addition to having a neater menu bar and a neater toolbar, Version 1.0 of MenuDraw contains an added functional feature that extends the original SimpleDraw program. We have provided the ability to delete the last line in our drawing operations with the menu bar command Edit > Delete Line. To demonstrate the procedure for editing menu items and linking them to program code, let’s return to the Resource View window in the workspace area and click on IDR_MAINFRAME to insert the menu bar into the Edit window. Click on the “Edit” item on the menu bar and then click on the “Undo” item to highlight it as shown in Figure 6.9. A right click on “Undo” will pop up the options menu and clicking on Properties will bring up the Properties window shown in Figure 6.10. Of course, several options are made available in the Properties window. The Popup item, for example, will pop-up another menu list if it is set to True.

We have mostly accepted the defaults in the Properties window. This includes leaving the ID text box unchanged to allow the name “ID_EDIT_UNDO” to serve as the event handler ID for the Delete Line

![](bbox=[0.085, 0.575, 0.895, 0.88])

Figure 6.9 Preparing to Edit the “Undo” Command