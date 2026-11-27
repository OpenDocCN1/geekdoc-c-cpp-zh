function is called to chain to the OnFileSave() function to save the document. For more information on the functions called earlier, the reader should consult the Index field under the Help menu of MSDN Library Visual Studio 6.0 [2].

The developer will have noticed the call to OnFileSaveAccessor() rather than a direct call to OnFileSave(); this is necessary since the OnFileSave() function has protected access and cannot be called upon the document pointer “pDoc”.

+   1. Add a public member function to the CDiagramEngDoc class with the following prototype: void CDiagramEngDoc::OnFileSaveAccessor(void).
+   2. Edit the function as shown to simply chain up to the OnFileSave() protected member function.

```
void CDiagramEngDoc::OnFileSaveAccessor()
{
    OnFileSave();
}
```

Another call made in the SaveAllDocuments() function was that to obtain the file path using GetFilePath().

+   1. Add a public member function to the CDiagramEngDoc class with the prototype const CString& GetFilePath(void).
+   2. Edit the function as shown to simply return the member variable “m_strFilePath”.

```
const CString& CDiagramEngDoc::GetFilePath()
{
    return m_strFilePath;
}
```

# 25.3.1.8 CDiagramEngApp::OnFileRecentFileOpen

The Recent File entry under the File menu is used to open the most recently used (MRU) files by the application, as shown by the highlighted entry in Figure 25.4, to open, e.g., the ordinary differential equation (ODE) model.

The file names that appear in this list are added by the AddToRecentFileList() function of the CWinApp class (as shown at the end of the OnFileOpen() function mentioned earlier). At present, when the user selects a recently used file, a document is opened with the correct

![](bbox=[0.18, 0.7, 0.82, 0.9])

FIGURE 25.4 Four MRU files displayed under the File menu with the ODE model highlighted.