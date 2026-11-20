establish whether checks should be next to bold, italic and underline, respectively, in the menu structure. Then, an integer is read and used to set font size (1-small, 2-medium, 3-large). Note use of the PerformClick method to simulate clicking on the corresponding menu option.

4. Use this code in the frmEdit FormClosing event method: private void frmEdit_FormClosing(object sender, FormClosingEventArgs e) {

```
// Open configuration file and write font values
StreamWriter outputFile = new StreamWriter(Application.StartupPath + "\\note.ini");
outputFile.WriteLine(mnuFmtBold.Checked);
outputFile.WriteLine(mnuFmtItalic.Checked);
outputFile.WriteLine(mnuFmtUnderline.Checked);
if (mnuFmtSizeSmall.Checked)
{
    outputFile.WriteLine(1);
}
else if (mnuFmtSizeMedium.Checked)
{
    outputFile.WriteLine(2);
}
else
{
    outputFile.WriteLine(3);
}
outputFile.Close();
}
```

This code does the ‘inverse’ of the procedure followed in the frmEdit Load event. The configuration file is opened for output. Three Boolean variables representing current status of the bold, italic, and underline check marks are written to the file. Then, an integer representing the selected font size is written prior to closing and saving the file.

5. Save the application (saved in Example 7-6 folder in LearnVCSE\VCSE Code\Class 7 folder). Run the application. You will see this error message: