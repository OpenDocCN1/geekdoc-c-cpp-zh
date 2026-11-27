| ID | Caption | Prompts |
|---|---|---|
| IDM_DELETE_ITEM | &Delete Item | Delete selected item\nDelete selected item |
| IDM_EDIT_DELETE_GROUPED_ITEMS | Delete &Grouped Items | Delete items enclosed by rectangle\nDelete grouped items |
| IDM_FINE_MOVE_ITEM | &Fine Move Item | Fine movement of item\nFine movement of item |
| IDM_INSERT_BEND_POINT | &Insert Bend Point | Insert bend point\nInsert bend point |
| IDM_SET_ITEM_PROPERTIES | &Set Properties | Set item properties\nSet item properties |

# 16.3 ADD MEMBERS TO THE CDiagramEngDoc CLASS

The flag-like member variable, “m_iFineMoveFlag”, set to “1”, indicates that the fine movement of an item initiated by the selection of the Context menu entry, Fine Move Item, is currently in the active state. This allows the to-be-completed OnKeyDown() function of the CDiagramEngView class to correctly process keyboard input used for item movement.

Hence, add a private integer member variable named “m_iFineMoveFlag” to the CDiagramEngDoc class. Initialize this variable to “0” in the CDiagramEngDoc class constructor as shown in bold: “0” indicates that no fine movement action can occur; a number greater than “0” indicates that such an action can occur.

```
CDiagramEngDoc::CDiagramEngDoc()
{
    // TODO: add one-time construction code here
    // DiagramEng (start)
    m_iKeyFlagTrack = 0;
    m_iFineMoveFlag = 0;
    m_iRubberBandCreated = 0;
    m_dDeltaLength = 50.0;
    // DiagramEng (end)
}
```

Now accessor methods are required to set and retrieve the value of the member variable, “m_iFineMoveFlag”. Hence, add two public member functions to the CDiagramEngDoc class with the following declarations and definitions.

+   1. void SetFineMoveFlag(int fine_move_flag)
+   2. int GetFineMoveFlag(void) const

```
void CDiagramEngDoc::SetFineMoveFlag(int fine_move_flag)
{
    // Set the member var.
    m_iFineMoveFlag = fine_move_flag;
}
int CDiagramEngDoc::GetFineMoveFlag() const
{
    // Return the member var.
    return m_iFineMoveFlag;
}
```