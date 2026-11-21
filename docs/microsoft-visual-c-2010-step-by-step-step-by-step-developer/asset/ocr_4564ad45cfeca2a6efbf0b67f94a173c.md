+   5. In the MainWindow constructor, add the following statements shown in bold type to construct the shortcut menu and populate it with the two menu items you have just created:

```
public MainWindow()
{
    ...
    windowContextMenu = new ContextMenu();
    windowContextMenu.Items.Add(saveMemberMenuItem);
    windowContextMenu.Items.Add(clearFormMenuItem);
}
```

The ContextMenu type contains a collection called Items that holds the menu items.

+   6. At the end of the newMember_Click event method, add the statement shown in bold type to associate the context menu with the form:

```
private void newMember_Click(object sender, RoutedEventArgs e)
{
    ...
    this.ContextMenu = windowContextMenu;
}
```

Notice that the application associates the shortcut menu with the form only when the new member functionality is available. If you were to set the ContextMenu property of the form in the constructor, the Save Member Details and Clear Details shortcut menu items would be available even when the controls on the form were disabled, which is not how you want this application to behave.

> > Tip You can disassociate a shortcut menu from a form by setting the ContextMenu property of the form to null.

+   7. On the Debug menu, click Start Without Debugging to build and run the application.

+   8. When the form appears, right-click the form and verify that the shortcut menu does not appear.

+   9. On the File menu, click New Member, and then input some details for a new member.

+   10. Right-click the form. On the shortcut menu, click Clear Form and verify that the fields on the form are reset to their default values.

+   11. Input some more member details. Right-click the form. On the shortcut menu, click Save Member Details. Verify that the “Member details saved” message box appears, and then click OK.

+   12. Close the form, and return to Visual Studio 2010.