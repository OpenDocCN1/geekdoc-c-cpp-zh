# Figure 5-45 Windows Save As dialog box

![](bbox=[0.273, 0.113, 0.873, 0.368])

and changed its name to saveFile. The following statement calls the control's ShowDialog method:

```
saveFile.ShowDialog();
```

The method returns a value indicating whether the user clicked the Save button or the Cancel button to dismiss the Save As dialog box. If the user clicks the Save button, the value DialogResult.OK is returned. If the user clicks the Cancel button, the value DialogResult.Cancel is returned. Assume saveFile is the name of a SaveFileDialog control. The following is an example of an if-else statement that calls the ShowDialog method and determines whether the user clicked the Save button or the Cancel button:

```
if (saveFile.ShowDialog() == DialogResult.OK)
{
    MessageBox.Show("You clicked the Save button.");
}
else
{
    MessageBox.Show("You clicked the Cancel button.");
}
```

# The Filename Property

When the user specifies a location and filename with the Save As dialog box, the file's path and filename are stored in the control's FileName property. Assume saveFile is the name of a SaveFileDialog control. The following code is an example of how you can display a Save As dialog box, and if the user clicks the Save button to dismiss the dialog box, open the selected file:

```
1 StreamWriter outputFile;
2
3 if (saveFile.ShowDialog() == DialogResult.OK)
4 {
5     // Create the selected file.
6     outputFile = File.CreateText(saveFile.FileName);
7
8     // Write data to the file..
9 }
10 else
```