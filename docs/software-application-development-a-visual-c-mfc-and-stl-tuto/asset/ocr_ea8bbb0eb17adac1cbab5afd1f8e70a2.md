menu entries, two functions need to be added for the UPDATE_COMMAND_UI event messages for the corresponding menu entry IDs:

+   1. Add an event-handler function, to the CDiagramEngView class, for the UPDATE_COMMAND_UI event message associated with the ID, ID_EDIT_UNDO, for the Undo menu entry, and edit it as shown.

+   2. Add an event-handler function, to the CDiagramEngView class, for the UPDATE_COMMAND_UI event message associated with the ID, ID_EDIT_REDO, for the Redo menu entry, and edit it as shown.

```
void CDiagramEngView::OnUpdateEditUndo(CCmdUI* pCmdUI)
{
    // TODO: Add your command update UI handler code here
    // DiagramEng (start)
    UINT nID = ID_EDIT_UNDO; // menu entry ID
    // Get the correct menu item
    // CMenu *pMenu = AfxGetApp()->GetMainWnd()->GetMenu(); // get the main wnd menu
    // If integer flag indicating whether undo is possible is: (0) disable menu entry, (1) enable menu entry
    if(GetDocument()->GetEditUndoFlag() == 0)
    {
        //pMenu->CheckMenuItem(nID, MF_UNCHECKED | MF_BYCOMMAND);
        //pMenu->EnableMenuItem(nID, MF_GRAYED | MF_BYCOMMAND);
        pCmdUI->Enable(FALSE);
    }
    else
    {
        //pMenu->CheckMenuItem(nID, MF_CHECKED | MF_BYCOMMAND);
        //pMenu->EnableMenuItem(nID, MF_ENABLED | MF_BYCOMMAND);
        pCmdUI->Enable(TRUE);
    }
    // DiagramEng (end)
}
```

The OnUpdateEditUndo() function gets the state of the CDiagramEngDoc member variable, “m_iEditUndoFlag”, retrieved by a call to GetEditUndoFlag() upon the document pointer, and then uses the pointer-to-class-Command-User-Interface, “pCCmdUT”, to call Enable(), with the appropriate Boolean argument: FALSE and TRUE imply disabling and enabling, respectively [2]. Alternatively, a pointer to the main menu may be obtained and EnableMenuItem() called, passing the menu entry ID and a flag combination.*

```
void CDiagramEngView::OnUpdateEditRedo(CCmdUI* pCmdUI)
{
    // TODO: Add your command update UI handler code here
    // DiagramEng (start)
    UINT nID = ID_EDIT_REDO; // menu entry ID
    // Get the correct menu item
    // CMenu *pMenu = AfxGetApp()->GetMainWnd()->GetMenu(); // get the main wnd menu
```

* Although CheckMenuItem() did work using “pMenu”, Enable() was called using (class Command-User-Interface) pointer, “pCmdUI”.