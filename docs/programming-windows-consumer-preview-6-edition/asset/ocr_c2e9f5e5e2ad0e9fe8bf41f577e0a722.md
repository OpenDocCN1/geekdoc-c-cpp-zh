```
void DisplayLineAndColumn()
{
    int line, col;
    editBox.GetPositionFromIndex(editBox.SelectionStart, out line, out col);
    LineColText.Text = String.Format("Line {0} Col {1}", line + 1, col + 1);

    if (editBox.SelectionLength > 0)
    {
        editBox.GetPositionFromIndex(editBox.SelectionStart + editBox.SelectionLength - 1,
                                     out line, out col);
        LineColText.Text += String.Format(" - Line {0} Col {1}", line + 1, col + 1);
    }
    ...
}
```

The constructor begins by fixing a little bug involving the editBox and resultContainer fields. The XAML parser definitely creates these fields during compilation, but they not set by the InitializeComponent call at run time.

The remainder of the constructor sets a fixed-pitch font in the TabbableTextBox based on the predefined fonts available from the LanguageFontGroup class. This is apparently the only way to get actual font family names from the Windows Runtime.

The remaining initialization occurs in the Loaded event handler because it needs to call the AppSettings.LoadAsync asynchronous method and asynchronous methods can't be called in constructors. The DataContext of the page is set to the AppSettings instance, as you probably anticipated from the data bindings in the BlankPage.xaml file.

The OnLoaded method begins by setting a default piece of XAML in the TabbableTextBox and calling ParseText to parse it. (You'll see how this works soon.) The TabbableTextBox is assigned keyboard input focus, and OnLoaded concludes by displaying the initial line and column, which is then updated whenever the TextBox selection changes.

You might wonder why SetDefaultXamlFile is defined as async and returns Task when it does not actually contain any asynchronous code. You'll see later that this method is used as an argument to another method in the file I/O logic, and that's the sole reason I had to define it oddly. The compiler generates a warning message because it doesn't contain any await logic.

# Parsing the XAML

The major job of XmlCrunchier is to pass a piece of XAML to XmlReader.Load and get out an object. A property of the AppSettings class named AutoParsing allows this to happen with every keystroke, or it waits until you press the Refresh button on the application bar.

If XmlReader.Load encounters an error, it raises an exception, and the program then displays that error in red in the status bar at the bottom and also colors the text in the TabbableTextBox