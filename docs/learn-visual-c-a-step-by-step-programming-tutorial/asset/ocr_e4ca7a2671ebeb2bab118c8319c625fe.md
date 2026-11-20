```
dlgSetup, the appropriate code is: dlgSetup.ShowDialog();
```

And the displayed dialog box is:

![](bbox=[0.3, 0.09, 0.73, 0.48])

The user makes any desired choices. Once complete, the **OK** button is clicked. At this point, various properties are available for use (namely **PageSettings** and **PrinterSettings**). **Cancel** can be clicked to cancel the changes. The ShowDialog method returns the clicked button. It returns **DialogResult.OK** if OK is clicked and returns **DialogResult.Cancel** if Cancel is clicked.

# Typical use of PageSetupDialog control:

+   > Set the **Name** property. Decide what options should be available.
+   > Use **ShowDialog** method to display dialog box, prior to printing.
+   > Use **PageSettings** and **PrinterSetting** properties to change printed output.