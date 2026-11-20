contains the MF_CHECKED flag, the item will be checked; the MF_UNCHECKED flag indicates the opposite. Here's how you can implement checking for the no element menu items:

```
void CSketcherView::OnContextMenu(CWnd* pWnd, CPoint point)
{
    CMenu menu;
    menu.LoadMenu(IDR_CONTEXT_MENU);    // Load the context menu
    CMenu* pContext = {};
    if(!p_selected)
    {
        pContext = menu.GetSubMenu(0);
    }
    else
    {
        pContext = menu.GetSubMenu(1);

        // Check color menu items
        ElementColor color(GetDocument()->GetElementColor(1));
        menu.CheckMenuItem(ID_COLOR_BLACK,
            (ElementColor::BLACK == color ? MF_CHECKED : MF_UNCHECKED) | MF_BYCOMMAND);
        menu.CheckMenuItem(ID_COLOR_RED,
            (ElementColor::RED == color ? MF_CHECKED : MF_UNCHECKED) | MF_BYCOMMAND);
        menu.CheckMenuItem(ID_COLOR_GREEN,
            (ElementColor::GREEN == color ? MF_CHECKED : MF_UNCHECKED) | MF_BYCOMMAND);
        menu.CheckMenuItem(ID_COLOR_BLUE,
            (ElementColor::BLUE == color ? MF_CHECKED : MF_UNCHECKED) | MF_BYCOMMAND);

        // Check element menu items
        ElementType type(GetDocument()->GetElementType(1));
        menu.CheckMenuItem(ID_ELEMENT_LINE,
            (ElementType::LINE == type ? MF_CHECKED : MF_UNCHECKED) | MF_BYCOMMAND);
        menu.CheckMenuItem(ID_ELEMENT_RECTANGLE,
            (ElementType::RECTANGLE == type ? MF_CHECKED : MF_UNCHECKED) | MF_BYCOMMAND);
        menu.CheckMenuItem(ID_ELEMENT_CIRCLE,
            (ElementType::CIRCLE == type ? MF_CHECKED : MF_UNCHECKED) | MF_BYCOMMAND);
        menu.CheckMenuItem(ID_ELEMENT_CURVE,
            (ElementType::CURVE == type ? MF_CHECKED : MF_UNCHECKED) | MF_BYCOMMAND);
    }
    ASSERT(pContext != nullptr);    // Ensure it's there
    pContext->TrackPopupMenu(TPM_LEFTALIGN | TPM_RIGHTBUTTON,
        point.x, point.y, this);
}
```

That's the context menu finished. You need to identify when an element is under the cursor next.

# IDENTIFYING AN ELEMENT UNDER THE CURSOR

It will be a very simple mechanism for identifying the element under the mouse cursor. A sketch element will be under the cursor whenever the cursor is within the enclosing rectangle for the element. For this to be effective, Sketcher must track whether or not there is an element under the cursor at all times.