![](bbox=[0.356, 0.011, 0.638, 0.306])

The user selects a color by making relevant choices. Once complete, the **OK** button is clicked. At this point, the **Color** property is available for use. **Cancel** can be clicked to cancel the color change. The ShowDialog method returns the clicked button. It returns **DialogResult.OK** if OK is clicked and returns **DialogResult.Cancel** if Cancel is clicked.

# Typical use of ColorDialog control:

+   > Set the **Name** property (perhaps change defaults concerning what color options are displayed).
+   > Use **ShowDialog** method to display dialog box.
+   > Use **Color** property in appropriate place in code.