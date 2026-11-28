menu item. If you need to insert a new menu item at the bottom of an existing menu, start the menu designer and simply select the desired menu or submenu. A Type Here box automatically appears at the bottom.

# Deleting Menu Items

To delete a menu item, start the menu designer and perform one of the following procedures:

+   - Right-click the menu item you wish to delete. On the pop-up menu, select Delete.
+   - Select the menu item you wish to delete and then press [Delete] on the keyboard.

# Rearranging Menu Items

You can move a menu item by clicking and dragging. Simply select it in the menu designer and drag it to the desired location.

# ToolStripMenuItem Click Events

You do not have to write code to display a menu or a submenu. When the user clicks a menu item that displays a menu or a submenu, Visual Studio automatically causes the menu or submenu to appear.

If a menu item does not have a menu or submenu to display, you make it functional by providing a Click event handler for it. For example, assume a menu system has a File menu with an Exit command, which causes the application to end. The menu item for the Exit command is named exitToolStripMenuItem. Here is the code for the object's Click event handler:

```
private void exitToolStripMenuItem_Click(object sender, EventArgs e)
{
    // Close the form.
    this.Close();
}
```

To write a Click event handler for a menu item, start the menu designer and then double-click the desired menu item. An empty event handler is created.

# Standard Menu Items

Although not all applications have identical menu systems, it is standard for most applications to have the following menu items:

+   - A File menu as the leftmost item on the menu strip.
+   - An Exit command on the File menu. This command ends the application.
+   - A Help menu as the rightmost item on the menu strip.
+   - An About command on the Help menu. This command displays a window giving basic information about the application.

You should also add these items to your menu systems because most Windows users expect to see them. You should also assign shortcut keys to the most commonly used commands. Study the menu system in an application such as Microsoft Word or Microsoft Excel to become familiar with a typical menu design.