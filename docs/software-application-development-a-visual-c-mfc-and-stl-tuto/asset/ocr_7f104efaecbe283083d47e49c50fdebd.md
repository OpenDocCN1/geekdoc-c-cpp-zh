```
int list_size = GetDocument()->GetSystemModel()->GetAnnotationList().
size();
UINT nID = ID_FORMAT_SHOW_ANNOTATIONS; // menu entry ID
// Get the correct menu item
CMenu *pMenu = AfxGetApp()->GetMainWnd()->GetMenu(); // get the main
wnd menu
// Check Annotation List Size
if(list_size == 0)
{
    pCmdUI->Enable(FALSE);
    pMenu->CheckMenuItem(nID, MF_UNCHECKED | MF_BYCOMMAND);
    return;
}
else if(list_size > 0)
{
    pCmdUI->Enable(TRUE);
}
// Check Display State
if(draw_an == 1)
{
    pMenu->CheckMenuItem(nID, MF_CHECKED | MF_BYCOMMAND);
}
else if(draw_an == 0)
{
    pMenu->CheckMenuItem(nID, MF_UNCHECKED | MF_BYCOMMAND);
}
// DiagramEng (end)
}
```

The CSystemModel "m_iDrawAnnotationFlag" variable is set in the CDiagramEngDoc::OnFormatShowAnnotations() method and is used to set or unset the check mark (CheckMenuItem()) of the format menu entry from within the CDiagramEngView::OnUpdateFormatShowAnnotations() function.

The enabling and disabling are done using the pointer-to-CCmdUI, "pCmdUI", and a call to Enable() with the appropriate Boolean argument; FALSE and TRUE imply disabling and enabling of the entry, respectively [2]. To place a check mark next to the menu item, first the address of the main menu, "pMenu", is retrieved via the pointer-to-CWinThread, "m_pMainWnd", obtained through GetMainWnd(), and then a call to CheckMenuItem() is made upon the menu pointer, where the first argument, "nID", is the ID of the Format menu entry, i.e., ID_FORMAT_SHOW_ANNOTATIONS, and the second argument is a combination of flags: MF_CHECKED or MF_UNCHECKED with MF_BYCOMMAND or MF_BYPOSITION [2].

# 30.9 EDIT MENU-BASED ACTIONS

Chapter 29 presented implementation details for the Cut, Copy, Paste, Undo, and Redo editing actions, which required the existence of a CClipboard object, "m_clipboard", and a list of system models, "listCSystemModel*> m_lsSystemModel", in the CDiagramEngDoc class. In order to cut and copy diagram entities, copy constructors were required for the main classes, and to undo and redo actions, the system models were retrieved from and stored in the system model list through the use of a CSystemModel copy constructor and an assignment operator. Now that