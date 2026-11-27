```
if(cancel == 1)
{
    return;
}

// Get the first document
// pDoc = GetDocumentGlobalFn(); // get a pointer-to-CDiagramEngDoc.

// While there are still valid documents
while(pDoc != NULL)
{
    if(pDoc != NULL) // check that there is in fact a doc,
    // i.e. the pDoc is not NULL
    {
        // The public OnFileCloseAccessor() is called since
        // OnFileClose() is protected.
        cancel = pDoc->OnFileCloseAccessor();

        // If user cancels a file-save action in the OnFileClose()
        // function then abort exit op.
        if(cancel == 1)
        {
            return;
        }
    }

    // Get the next document
    pDoc = GetDocumentGlobalFn(); // get a pointer-to-CDiagramEngDoc
    // (the next doc).
}

// DiagramEng (end)
```

The OnWndCloseAllDocs() function is essentially the same as the OnAppExit() function, invoking SaveAllDocuments() before iterating through the documents calling OnFileCloseAccessor() introduced earlier, but differs by not calling CWinApp::OnAppExit() prior to returning. The OnFileCloseAccessor() function is simply the public accessor function of the CDiagramEngDoc class which calls the protected method, OnFileClose(), discussed earlier.

# 25.3.2 Main Frame-Based Event-Handler Functions

The Child frame-based serialization related functions included the CDiagramEngDoc class member methods, OnFileOpen(), OnFileSaveAs(), OnFileSave(), OnFileSaveAccessor(), OnFileClose(), and OnFileCloseAccessor(), and the CDiagramEngApp methods, OnAppExit(), OnFileOpen(), OnFileRecentFileOpen(), OnWndCloseAllDocs(), and SaveAllDocuments(). The Main frame-based serialization functions, typically of the CMainFrame class, are associated with the Open and Recent File entries under the File menu as shown in Table 25.20. An event-handler function needs to be added for the ID, ID_FILE_OPEN: the OnFileRecentFileOpen() function has already been added to the CDiagramEngApp class. However, although the event-handler function for the ID_FILE_OPEN ID can be added to the CMainFrame class, it is easier to add it to the CDiagramEngApp class since the application-based functions can be called directly without requiring to be called upon the application object, “theApp”, for which there may be restricted access!