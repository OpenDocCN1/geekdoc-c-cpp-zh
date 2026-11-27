```
void CDiagramEngDoc::OnFileSaveAs()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    BOOL digType = FALSE;
    FALSE >> File Save dig,
    CString strDefExt = ".txt"; // default file extension
    CString strFileName = "model_data.txt"; // file name
    CString strFilter = "All Files (*.*)|*.*|Plain Text (*.txt)|*.txt||",
    // string pairs specifying filters for file list box
    DWORD dwFlags = OFN_ENABLESIZING | OFN_HIDEREADONLY; // customization
    flags

    // Create a CFileDialog wnd
    CFileDialog digFileDialog(dlgType,
    strDefExt, strFileName, dwFlags,
    strFilter, NULL);

    if(dlgFile.DoModal() == IDOK)
    {
    m_strFilePath = digFile.GetPathName(); // get the file path
    and name
    SetTitle(m_strFilePath); // set the title of the current doc
    WriteDiagramEngDataToFile(m_strFilePath, 1); // 1 implies
    overwrite warning will appear
    }
    // DiagramEng (end)
}
```

The member variable "m_strFilePath" is passed into the WriteDiagramEngDataToFile() function with a flag-like variable used for message display, here the number "1", indicating that if the file already exists, then a message is displayed to the user and provides the option to overwrite the existent file.

# 25.3.1.4 CDiagramEngDoc::OnFileSave()

The Save option allows the user to save a system model diagram; if the document content has changed (IsModified()) and has not yet been saved to a file (m_strFilePath == ""), then the Save As dialog should appear to obtain a file path from the user. If a file path already exists, then the document content is written directly (without prompting) to the file specified by the path "m_strFilePath".

+   1. Add an event-handler function associated with the ID_FILE_SAVE object ID for the CDiagramEngDoc class with the prototype void CDiagramEngDoc::OnFileSave(void).
+   2. Edit the function as shown to either prompt for a file name should one not already exist, or save directly to an existing file.

```
void CDiagramEngDoc::OnFileSave()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)

    // Check whether document has been modified: non-zero => modified,
    zero => not modified
```