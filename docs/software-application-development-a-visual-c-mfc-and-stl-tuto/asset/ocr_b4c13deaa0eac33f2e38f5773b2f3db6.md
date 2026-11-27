# 25.3.1.2 CDiagramEngDoc::ReadDiagramEngDataFromFile()

The CDiagramEngDoc::OnFileOpen() function calls the ReadDiagramEngDataFromFile() method to open an existing document whose data are used to reconstruct a system model.

+   1. Add a public member function to the CDiagramEngDoc class with the prototype int CDiagramEngDoc::ReadDiagramEngDataFromFile(CString file_path).

+   2. Edit the function as shown to print out the file path and name: this function will be completed in the section concerning the reading of data from a file (later).

```
int CDiagramEngDoc::ReadDiagramEngDataFromFile(CString file_path)
{
 int file_flag = 0; // (0) no error, (1) error
 CString sMsg; // main msg string
 UINT nType = MB_OK; // style of mag. box
 UINT nIDhelp = 0; // help context ID for the msg.

 sMsg.Format("\n File path: %s\n", file_path);
 AfxMessageBox(sMsg, nType, nIDhelp);

 return file_flag;
}
```

# 25.3.1.3 CDiagramEngDoc::OnFileSaveAs()

The Save As option under the File menu allows the user to save a document in a particular user-specified file.

+   1. Add an event-handler function associated with the ID_FILE_SAVE_AS object ID for the CDiagramEngDoc class with the prototype void CDiagramEngDoc::OnFileSaveAs(void).

+   2. Edit the function as shown to create the familiar Save As dialog window, obtaining the file path from the user input, setting the document window title using SetTitle(), and then calling the to-be-added WriteDiagramEngDataToFile() function, to save the model data to a file. The dialog type is set to FALSE, indicating that a Save As dialog window is to be presented, as shown in Figure 25.2.

![](bbox=[0.285, 0.685, 0.715, 0.875])

FIGURE 25.2 CFileDialog Save As dialog object created in the OnFileSaveAs() function.