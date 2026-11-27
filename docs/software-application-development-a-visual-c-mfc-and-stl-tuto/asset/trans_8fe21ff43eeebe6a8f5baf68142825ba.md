

## 25.3.1.2 CDiagramEngDoc::ReadDiagramEngDataFromFile()

CDiagramEngDoc::OnFileOpen() 函数调用 ReadDiagramEngDataFromFile() 方法来打开现有文档，其数据用于重构系统模型。

- 1. 向 CDiagramEngDoc 类添加一个公共成员函数，原型为 int CDiagramEngDoc::ReadDiagramEngDataFromFile(CString file_path)。
- 2. 按所示编辑该函数以打印文件路径和名称：此函数将在关于从文件读取数据的章节中完成（稍后）。

```
int CDiagramEngDoc::ReadDiagramEngDataFromFile(CString file_path)
{
 int file_flag = 0; // (0) no error, (1) error
 CString sMsg; // main msg string
 UINT nType = MB_OK; // style of msg. box
 UINT nIDhelp = 0; // help context ID for the msg.

 sMsg.Format("\n File path: %s\n", file_path);
 AfxMessageBox(sMsg, nType, nIDhelp);

 return file_flag;
}
```

## 25.3.1.3 CDiagramEngDoc::OnFileSaveAs()

文件菜单下的“另存为”选项允许用户将文档保存到用户指定的特定文件中。

- 1. 为 CDiagramEngDoc 类添加与 ID_FILE_SAVE_AS 对象 ID 关联的事件处理函数，原型为 void CDiagramEngDoc::OnFileSaveAs(void)。
- 2. 按所示编辑该函数以创建熟悉的“另存为”对话框窗口，从用户输入中获取文件路径，使用 SetTitle() 设置文档窗口标题，然后调用即将添加的 WriteDiagramEngDataToFile() 函数，将模型数据保存到文件。对话框类型设置为 FALSE，表示将呈现“另存为”对话框窗口，如图 25.2 所示。

![](img/6111abe16905abce988c6281cdf49178_794_0.png)

图 25.2 在 OnFileSaveAs() 函数中创建的 CFileDialog “另存为”对话框对象。

```
void CDiagramEngDoc::OnFileSaveAs()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    BOOL dlgType = FALSE;
    // FALSE: File Save dialog
    CString strDefExt = ".txt"; // default file extension
    CString strFileName = "model_data.txt"; // file name
    CString strFilter = "All Files (*.*)|*.*|Plain Text (*.txt)|*.txt||"
    // string pairs specifying filters for file list box
    DWORD dwFlags = OFN_ENABLESIZING | OFN_HIDEREADONLY; // customization flags

    // Create a CFileDialog wnd
    CFileDialog digFileDialog(dlgType,
    strDefExt, strFileName, dwFlags,
    strFilter, NULL);

    if(digFileDialog.DoModal() == IDOK)
    {
    m_strFilePath = digFileDialog.GetPathName(); // get the file path and name
    SetTitle(m_strFilePath); // set the title of the current doc
    WriteDiagramEngDataToFile(m_strFilePath, 1); // 1 implies overwrite warning will appear
    }
    // DiagramEng (end)
}
```

成员变量 "m_strFilePath" 传递给 WriteDiagramEngDataToFile() 函数，随附一个类似标志的变量用于消息显示，此处为数字 "1"，表示如果文件已存在，则向用户显示一条消息并提供覆盖现有文件的选项。

## 25.3.1.4 CDiagramEngDoc::OnFileSave()

“保存”选项允许用户保存系统模型图；如果文档内容已更改（IsModified()）且尚未保存到文件（m_strFilePath == ""），则应出现“另存为”对话框以从用户处获取文件路径。如果文件路径已存在，则文档内容将直接（无需提示）写入路径 "m_strFilePath" 指定的文件中。

- 1. 为 CDiagramEngDoc 类添加与 ID_FILE_SAVE 对象 ID 关联的事件处理函数，原型为 void CDiagramEngDoc::OnFileSave(void)。
- 2. 按所示编辑该函数，以在不存在文件名时提示输入文件名，或直接保存到现有文件。

```
void CDiagramEngDoc::OnFileSave()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)

    // Check whether document has been modified: non-zero => modified,
    // zero => not modified
    if(IsModified())
    {
        // Check whether a file path already exists
        if(m_strFilePath == "")
        {
            OnFileSaveAs();
        }
        else
        {
            WriteDiagramEngDataToFile(m_strFilePath, 0);
        }
    }
    // DiagramEng (end)
}
```

此处调用 WriteDiagramEngDataToFile() 函数，将类似标志的变量设置为 "0"，表示在执行文件保存操作时，不会向用户显示关于文件覆盖的诊断消息，因为保存的意图是覆盖文件路径 "m_strFilePath" 指定的现有文件的内容。

## 25.3.1.5 CDiagramEngDoc::OnFileClose()

文件菜单下的“关闭”选项首先使用 IsModified() 检查当前文档是否已修改；如果是，则会出现提示，询问用户是否应在可能通过 OnCloseDocument() 关闭文档之前保存对文档的更改。

- 1. 为 CDiagramEngDoc 类添加与 ID_FILE_CLOSE 对象 ID 关联的事件处理函数，原型为 int CDiagramEngDoc::OnFileClose(void)。
- 2. 按所示编辑该函数，以在可能关闭文档之前提示用户保存对文档所做的任何更改。

```
int CDiagramEngDoc::OnFileClose()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    int btnSel; // button selection
    int cancel = 0; // flag denoting cancellation of file-save action:
    // (0) no cancel, (1) cancel

    // Check whether document has been modified: non-zero => modified,
    // zero => not modified
    if(IsModified())
    {
        btnSel = AfxMessageBox("\n Do you want to save changes to the document? \n", MB_YESNOCANCEL, 0);

        if(btnSel == IDYES) // save changes
        {
            OnFileSave();
        }
        else if(btnSel == IDNO) // do not save changes
        {
            // no action to save
        }
        else if (btnSel == IDCANCEL)
        {
            cancel = 1;
            return cancel;
        }
    }
    // Close the document (regardless)
    OnCloseDocument();
    return cancel;
    // DiagramEng (end)
}
```

开发者会注意到，如果文档已修改，则会出现一个消息框，允许用户根据所选按钮保存内容：如果选择“是”，则调用 OnFileSave() 函数并关闭文档；如果选择“否”，则仅关闭文档；如果选择“取消”，则不执行保存或关闭文档的操作，并且函数返回将“cancel”设置为 1。此标志在如下所述的 CDiagramEngApp::OnAppExit() 函数中是必需的。

## 25.3.1.6 CDiagramEngApp::OnAppExit()

目前，应用程序退出默认通过位于“Apuui.cpp”源文件中的 CWinApp::OnAppExit() 函数执行。如果开发者在 CSystemModel 析构函数中设置断点，使用调试器运行程序并尝试退出应用程序，则可以观察调用堆栈并在函数调用列表中找到 CWinApp::OnAppExit() 函数。此处将通过为 CDiagramEngApp 类的 ID_APP_EXIT 对象 ID 添加事件处理函数来覆盖此默认退出机制，以便可以使用最近添加的 OnFileClose() 函数关闭活动文档，然后调用现有的 CWinApp::OnAppExit() 函数来终止应用程序。

- 1. 为 CDiagramEngApp 类添加与 ID_APP_EXIT 对象 ID 关联的事件处理函数，原型为 `void CDiagramEngApp::OnAppExit(void)`。该函数将出现在“DiagramEng.cpp”源文件中。
- 2. 按所示编辑该函数，以首先提示用户保存文档内容，然后获取当前文档的指针并检查其是否有效，即是否确实存在文档，如果是，则在适当情况下关闭当前文档，最后退出应用程序。

```
void CDiagramEngApp::OnAppExit()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)
    int cancel = 0;    // flag indicating whether exit should
                       // be cancelled: (0) do not cancel, (1) cancel
    CDiagramEngDoc *pDoc = NULL;    // pDoc used to call CDiagramEngDoc fns.

    // Save document contents
    cancel = SaveAllDocuments();
    if(cancel == 1)
```

