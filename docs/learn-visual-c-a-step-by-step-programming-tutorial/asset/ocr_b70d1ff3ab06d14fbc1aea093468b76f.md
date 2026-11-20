4. The two new menu options need code. Use this code in the mnuFileOpen Click event: private void mnuFileOpen_Click(object sender, EventArgs e)

```
{
 if (dlgOpen.ShowDialog() == DialogResult.OK)
 {
 StreamReader inputFile = new StreamReader(dlgOpen.FileName);
 txtEdit.Text = inputFile.ReadToEnd();
 inputFile.Close();
 txtEdit.SelectionLength = 0;
 }
}
```

5. And for the mnuFileSave Click method, use this code: private void mnuFileSave_Click(object sender, EventArgs e)

```
{
 if (dlgSave.ShowDialog() == DialogResult.OK)
 {
 StreamWriter outputFile = new StreamWriter(dlgSave.FileName);
 outputFile.Write(txtEdit.Text);
 outputFile.Close();
 }
}
```

6. Save your application (saved in Example 7-7 folder in the LearnVCSE\\VCSE Code\\Class 7 folder). Run it and test the Open and Save functions. Note you have to save a file before you can open one.

Note, too, that after opening a file, text is displayed based on current format settings. It would be nice to save formatting information along with the text. You could do this by saving an additional file with the format settings (bold, italic, underline status and font size). Then, when opening the text file, open the accompanying format file and set the saved format. Note this is much like having a configuration file for each saved text file. See if you can make these modifications. In Class 10, we will see another text control (the rich text box) that saves formatting at the same time it saves the text.

Another thing you could try: Modify the message box that appears when you try to Exit. Make it ask if you wish to save your file before exiting - provide Yes, No, Cancel buttons. Program the code corresponding to each possible response. Use calls to existing methods, if possible.