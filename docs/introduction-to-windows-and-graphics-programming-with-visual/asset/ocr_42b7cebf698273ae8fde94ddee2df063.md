![](bbox=[0.106, 0.146, 0.893, 0.447])

# Figure 6.2 Showing the Menu Bar in the Edit Window

accelerator key for “New”. This means that striking “N” while pressing the control key has the same effect as clicking on “New”.

The drop down “Edit” menu for MenuDraw 0.0 contains more items than we need. We would like to retain the “Undo” item but all of the others should be deleted. To do this, we return to the menu bar in the resource Edit window (Figure 6.2) and click on “Edit” to see its drop down list. This time we click on the small separator line under “Undo” to highlight it. Striking the Delete key deletes it and moves the highlight to “Cut”. Delete “Cut” and all of the items below it. If you now build and execute the program, a click on Edit will show only the “Undo” item and since we have not yet provided a function for the Undo command, it will appear grayed out. In this process, if you find that a “Build” operation leaves you with a compiler or linker error related to the resource files, switch to “Rebuild” to perform a full recompile and relink.

Returning to the menu bar in the resource Edit window, the “View” and “Help” items remain. The drop down “View” menu contains “Toolbar” and “Status Bar” items. These are both useful to control the presence of the toolbar and the status bar in the window and we can leave