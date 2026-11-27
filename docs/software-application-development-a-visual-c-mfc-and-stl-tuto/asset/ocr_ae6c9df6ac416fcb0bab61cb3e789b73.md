```
// Get the correct menu item
CMenu *pMenu = AfxGetApp()->GetMainWnd()->GetMenu(); // get the main
wnd menu
//CMenu *pSubMenu = pMenu->GetSubMenu(2); // get submenu: (0) File,
// (1) Edit, (2) View. Actually unnecc.

// If the integer flag, to enable/disable setting of viewport scale
// to fit view window, modulus two, is zero, then uncheck menu item
if (m_iAutoFitFlag&2 == 0)
{
    //pSubMenu->CheckMenuItem(nID, MF_UNCHECKED | MF_BYCOMMAND);
    // inconsistent behaviour when using the maximize button
    pMenu->CheckMenuItem(nID, MF_UNCHECKED | MF_BYCOMMAND);
}
else
{
    //pSubMenu->CheckMenuItem(nID, MF_CHECKED | MF_BYCOMMAND);
    // inconsistent behaviour when using the maximize button
    pMenu->CheckMenuItem(nID, MF_CHECKED | MF_BYCOMMAND);
}

// DiagramEng (end)
```

The purpose of the function is to toggle the check mark reflecting the view-based toggling of the OnViewAutoFitDiagram() function; if the SetScaleToFitSize() function is called in the latter, then upon exiting the function, the "m_iAutoFitFlag" modulus two will not have value zero, and hence, the Auto Fit Diagram entry under the View menu will have a check mark beside it (1%2 != 0).

To accurately place a check mark next to the menu item, first, the address of the main menu, "pMenu", is retrieved via the pointer-to-CWinThread, "m_pMainWnd", obtained through GetMainWnd(), then a call to CheckMenuItem() is made upon the menu pointer, where the first argument, "nID", is the ID of the View menu entry, i.e. ID_VIEW_AUTO_FIT_DIAGRAM, and the second argument is a combination of flags: MF_CHECKED or MF_UNCHECKED with MF_BYCOMMAND or MF_BYPOSITION [2].

An aside: initially a pointer to the main menu was retrieved, and then the address of the submenu, "pSubMenu", was obtained via a call to GetSubMenu(2), where the argument refers to the submenu with index two, i.e., the View menu (File, Edit (1), and View (2)). However, there appeared to be a problem when calling CheckMenuItem() upon the submenu pointer. If the user creates a drawing in a child document that is not maximized to fit the main window, then upon selecting and deselecting the Auto Fit Diagram entry, the check mark would correctly appear and disappear, respectively, next to the View menu entry. However, if the child document is maximized to fit the parent window, then the state of the menu item is persistently that prior to maximizing the window regardless of whether the Auto Fit Diagram state is toggled. This is inconsistent, as indicated in the comments in the code earlier, and hence, the main menu pointer, "pMenu", rather than the submenu pointer, "pSubMenu", was used to call CheckMenuItem() instead.

Figure 28.5 shows the before and after states of fitting a diagram to the window extents: (a) the state equation diagram that is larger than the window size with scroll bars visible and (b) the same diagram scaled to fit the window whereupon the scroll bars automatically disappear.