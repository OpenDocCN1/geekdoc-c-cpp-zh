+   5. Add an event handler for the Click event of each menu item as shown in figure 24-7. Then, delete any code that's left over from the SDI version of the application.

+   6. Run and test the application. You should be able to display and use multiple versions of either form, you should be able to close the active child form, and you should be able to exit the application, closing all child forms.

# Add the Window menu to the parent form

+   7. Use the Menu Designer to add a Window menu to the right of the File menu. Then, add three items to this menu that will let the user arrange the forms in a cascaded, vertical, or horizontal layout.

+   8. Right-click in the Window menu and select the Edit DropDownItems command. Then, click on each menu item and enter an appropriate name for it.

+   9. Code an event handler for the Click event of each of the items in the Window menu. Each event handler should use the LayoutMdi method of the form to arrange the child forms using one of the members of the MdiLayout enumeration as shown in figure 24-7.

+   10. Set the MdiWindowListItem property of the menu strip to the name of the Window menu.

+   11. Run the application and display two or more instances of each form. Then, use the items in the Window menu to arrange the open forms and to move from one form to another.

# Add the Action menu to one child form

+   12. Use the Menu Designer to add an Action menu to the Future Value form. Then, add the Clear and Calculate items to this menu.

+   13. Code the event handlers for these items as described in figure 24-5.

+   14. Run the application and display two or more instances of each form. Note that the Action menu is only displayed when a Future Value form is the active child form, not when a Depreciation form is the active child form.

# Add a toolbar and help

+   15. Add a ToolStrip control to the main form and add the Future Value and Depreciation buttons as described in figure 24-8. The two icons for the buttons are stored in the C:\C# 2012\Chapter 24 folder.

+   16. Add a View menu that has a checked Toolbar item. Then, write the code that uses this menu item to display and hide the toolbar as described in figure 24-9, and add the code that handles the Click event of the buttons on the toolbar.

+   17. Add tool tips and context-sensitive help information for both the Future Value form and the Depreciation form as described in figure 24-10.

+   18. Run the application and test it to make sure the toolbar and the help are working properly, and the entire interface is “user friendly.”