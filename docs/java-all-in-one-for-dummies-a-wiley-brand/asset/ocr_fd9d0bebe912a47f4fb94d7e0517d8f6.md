The JFileChooser class has many additional methods that you can use to tailor its appearance and behavior in just about any way imaginable. Table 1-2 lists the commonly used constructors and methods of this powerful class.

| Constructor | Description |
| :--- | :--- |
| `JFileChooser()` | Creates a file chooser that begins at the user's default directory. On Windows systems, this directory is usually `My Documents`. |
| `JFileChooser(File file)` | Creates a file chooser that begins at the location indicated by the file parameter. |
| `JFileChooser(String path)` | Creates a file chooser that begins at the location indicated by the path string. |
| Method | Description |
| `void addChoosableFileFilter(FileFilter filter)` | Adds a file filter to the chooser. |
| `File getSelectedFile()` | Returns a `File` object for the file selected by the user. |
| `File[] getSelectedFiles()` | Returns an array of `File` objects for the files selected by the user if the file chooser allows multiple selections. |
| `void setAcceptAllFileFilterUsed(boolean value)` | If false, removes the All Files filter from the file chooser. |
| `void setApproveButtonText(String text)` | Sets the text for the Approve button. |
| `void setDialogTitle(String title)` | Sets the title displayed by the file-chooser dialog box. |
| `void setFileHidingEnabled(boolean value)` | Doesn't show hidden files if true. |
| `void setMultiSelectionEnabled(boolean value)` | Allows the user to select more than one file if true. |
| `int showDialog(Component parent, String text)` | Displays a custom dialog box with the specified text for the Accept button. The return values are `JFileChooser.CANCEL_OPTION`, `APPROVE_OPTION`, and `ERROR_OPTION`. |