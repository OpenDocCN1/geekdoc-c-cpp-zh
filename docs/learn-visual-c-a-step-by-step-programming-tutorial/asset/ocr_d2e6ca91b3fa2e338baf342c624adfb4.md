```
return;
}
else
{
    this.Close();
}
}
```

```
If mnuFmtBold is clicked, the program toggles the current bold status: private void mnuFmtBold_Click(object sender, EventArgs e) {
   // Toggle bold font status
   mnuFmtBold.Checked = !mnuFmtBold.Checked;
   ChangeFont();
}
```

```
If mnuFmtItalic is clicked, the program toggles the current italic status: private void mnuFmtItalic_Click(object sender, EventArgs e) {
   // Toggle italic font status
   mnuFmtItalic.Checked = !mnuFmtItalic.Checked;
   ChangeFont();
}
```

```
If mnuFmtUnderline is clicked, the program toggles the current underline status: private void mnuFmtUnderline_Click(object sender, EventArgs e) {
   // Toggle underline font status
   mnuFmtUnderline.Checked = !mnuFmtUnderline.Checked; ChangeFont();
}
```

```
If either of the three size sub-menus is clicked (we use one method for all three Click events), indicate the appropriate check mark location and change the font size: private void mnuSize_Click(object sender, EventArgs e) {
   //determine which size was clicked
   string sizeClick = ((ToolStripMenuItem) sender).Text; mnuFmtSizeSmall.Checked = false;
   mnuFmtSizeMedium.Checked = false;
   mnuFmtSizeLarge.Checked = false;
   switch (sizeClick)
   {
      case "&Small":
         fontSize = 8;
         mnuFmtSizeSmall.Checked = true;
         break;
```