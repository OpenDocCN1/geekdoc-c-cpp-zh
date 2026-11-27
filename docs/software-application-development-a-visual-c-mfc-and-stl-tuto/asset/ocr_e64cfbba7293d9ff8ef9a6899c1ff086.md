# TABLE 22.4
## Context Menu Settings: IDs, Captions, and Prompts with the New IDM_SET_OUTPUT_SIGNAL Entry

| ID | Caption | Prompts: Status Bar and Tooltips |
|---|---|---|
| IDM_DELETE_ITEM | &Delete Item | Delete selected item\nDelete selected item |
| ID_EDIT_DELETE_GROUPED_ITEMS | &Delete &Grouped Items | Delete items enclosed by rectangle\nDelete grouped items |
| IDM_FINE_MOVE_ITEM | &Fine Move Item | Fine movement of item\nFine movement of item |
| IDM_INSERT_BEND_POINT | &Insert Bend Point | Insert bend point\nInsert bend point |
| IDM_REVERSE_BLOCK_DIREC | &Reverse Block | Reverse block direction\nReverse block direction |
| IDM_SET_OUTPUT_SIGNAL | Set &Output Signal | Set block-output connection-based signal\nSet output signal |
| IDM_SET_ITEM_PROPERTIES | &Set Properties | Set item properties\nSet item properties |

# 22.6.2.1 Add a Context Menu Entry to Set the Initial Output Signal

Table 22.4 shows the current Context menu settings: the new menu item Set Output Signal to be added is shown in bold. Navigate to the Menu Designer and select the menu with ID: IDR_CONTEXT_MENU. Drag the blank entry at the bottom of the context menu list, i.e., the entry below Set Properties, and place this in between Reverse Block and Set Properties (alphabetical order). Add the menu entry listed in Table 22.4 in bold, with the ID, caption, and prompts.

# 22.6.2.2 Add an Event-Handler Function Named OnSetOutputSignal()

Attach functionality to the event message for the new entry: invoke the ClassWizard (ignore the Adding a Class dialog window and press cancel), choose the class name to be CDiagramEngDoc, and select the Object ID to be IDM_SET_OUTPUT_SIGNAL. Add a function to the Command message, naming it OnSetOutputSignal(), and edit the code as shown in the following.

```
void CDiagramEngDoc::OnSetOutputSignal()
{
    // TODO: Add your command handler code here
    // CDOgram (start)
    double dist; // Euclidean dist bw. block posn and point posn.
    double width; // block width
    CPoint blkPosn; // block posn.
    CPoint point; // local point var.
    CString sMsg; // main msg string
    UINT nType = MB_OK; // style of msg. box
    UINT nDHelp = 0; // help context ID for the msg.
    list<CBlock*>::iterator it_blk; // iterator
    // Get the point at which the context menu was invoked
    point = m_pContextMenu; // init a local copy.
    // Print msg.
    //sMsg.Format("\nCDiagramEngDoc::OnSetOutputSignal()",
    point (x,y) = ($d,$d) \n", point.x, point.y);
    //AfxMessageBox(sMsg, nType, nDHelp);
}
```