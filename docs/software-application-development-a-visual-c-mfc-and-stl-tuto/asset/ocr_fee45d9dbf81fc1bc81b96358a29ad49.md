```
void CMainFrame::OnUpdateViewTbCommonBlocks(CCmdUI* pCmdUI)
{
 // TODO: Add your command update UI handler code here
 // DiagramEng (start)
 // Check the status of the Common Blocks Toolbar (IDR_TB_COMMON_BLOCKS)
 // NOTE: get style of toolbar and mask out for the WS_VISIBLE style flag.
 // If the flag is in the current toolbar style, then the toolbar is visible.
 // The SetCheck() allows checking and unchecking the toolbar MENU entry (in the View menu here).
 pCmdUI->SetCheck(((m_wndTBCCommonBlocks.GetStyle() & WS_VISIBLE) != 0));
 // DiagramEng (end)
}
```

Add an event-handler function to the CMainFrame class, for the COMMAND event message of the ID_VIEW_TB_COMMON_BLOCKS menu entry. Edit the code as shown in the following to show or hide the toolbar.

```
void CMainFrame::OnViewTbCommonBlocks()
{
 // TODO: Add your command handler code here
 // DiagramEng (start)
 BOOL bShow;
 // Check state of Common Ops. toolbar
 bShow = ((m_wndTBCCommonBlocks.GetStyle() & WS_VISIBLE) != 0);
 // Switch state
 // NOTE: & of toolbar, bool show/hide toolbar, delay showing toolbar (FALSE => no delay)
 ShowControlBar(af_wndTBCCommonBlocks, bShow, FALSE);
 // Recalculate layout
 RecalcLayout();
 // DiagramEng (end)
}
```

Now the Common Ops. Toolbar and Common Blocks Toolbar entries under the View menu may be selected to show or hide the corresponding toolbar.

# ## 2.5.5 Add Event-Handler Functions for the Menu Entries

Simple event-handler functions may be added for the COMMAND event messages for all the added menu entries as shown in Table 2.8. The Common Operations toolbar buttons share the same object IDs as those of the menu items; hence, the functionality caters for both the menu items and the toolbar buttons (except for the Track Multiple Items button that does not have a corresponding menu entry and will be covered in a later chapter).

+   1. Navigate to the Menu folder in the Workspace pane and double-click the IDR_CHILDMENU to make the menu visible.
+   2. Right-click the editor area (right hand side) and select the ClassWizard from the pop-up menu.