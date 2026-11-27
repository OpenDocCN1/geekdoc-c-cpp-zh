# 24.3 CREATE THE TOOLBAR EDIT BOX

An Edit box control variable needs to be added to the CMainFrame class in order that an Edit box control can be added to the Common Operations toolbar.

+   1. Add a protected member variable to the CMainFrame class with the name “m_pEditEditBox” of type pointer-to-CEdit (CEdit*).
+   2. Edit the CMainFrame::OnCreate() function as shown in bold to construct the Edit box and place it on the Common Operations toolbar (the rest of the function remains unchanged from Chapter 12).

```
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    ...
    // DiagramEng (start)
    ...
    // -- CREATE THE CommonOps TOOLBAR
    // NOTE: 'this' is the ptr to the parent frame wnd to which the
    // toolbar will be attached.
    // CreateEx creates the toolbar.
    // LoadToolBar loads the toolbar specified by the ID
    if (!m_wndToolBar.CreateEx(this, TBSTYLE_FLAT, WS_CHILD |
        WS_VISIBLE | CBRS_TOP | CBRS_GRIPPER | CBRS_TOOLTIPS | CBRS_FLYBY |
        CBRS_SIZE_DYNAMIC) ||
        !m_wndToolBar.LoadToolBar(IDR_TB_COMMON_OPS))
    {
        // Failed to create msg.
        TRACE0("Failed to create toolbar\n");
        return -1;
    }
    ...
    // -- PLACING AN EDIT BOX ON THE CommonOps TOOLBAR
    // Properties of Edit box Control to be placed on CommonOps Toolbar
    int nEditBoxWidth = 200; // with of the Edit box control
    int nIndex = 10; // index of button or separator whose info
    // is to be set: btns (0-8), separator (9), separator placeholder (10)
    ...
    // Set Properties of Placeholder Separator for Edit box Control
    m_wndTBCommonOps.SetButtonInfo(nIndex, IDC_EB_COTB_TIME,
        TBBS_SEPARATOR, nEditBoxWidth);
    // Get the rectangle coords of the placeholder where the Edit box
    // will be created.
    CRect rect;
    m_wndTBCommonOps.GetItemRect(nIndex, &rect); // nIndex is index of
    // button or separator whose rectangle cords are rqd.
    ...
    // Construct the CEdit object.
    m_pEditEditBox = new CEdit;
    ...
    m_pEditEditBox->Create(ES_LEFT|ES_READONLY|WS_BORDER|WS_
        CHILD|WS_VISIBLE, rect, &m_wndTBCommonOps, IDC_EB_COTB_TIME);
    // -- END OF PLACING AN EDIT BOX ON THE CommonOps TOOLBAR
    // -- END CREATION OF CommonOps TOOLBAR
```