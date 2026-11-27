```
CToolBar m_wndToolBar;
CTreeDialog m_TreeDlgBar; // -- STEP 7: CONVERSION of CDialog to
CDialogBar
```

```
// Generated message map functions
protected:
//{{AFX_MSG(CMainFrame)
afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
// NOTE - the ClassWizard will add and remove member functions
// here.
// DO NOT EDIT what you see in these blocks of generated code !
//}}AFX_MSG
DECLARE_MESSAGE_MAP()
};
```

# 12.3.8 STEP 8: INVOKE THE Create() METHOD FOR THE NEW CDialogBar INSTANCE

The original dialog window has now been converted to a dialog bar and an instance is
declared in the CMainFrame class. To complete the creation of this CTreeDialog instance
as a dialog bar, the Create() function needs to be called on the member object from within
CMainFrame::OnCreate(), i.e., "m_TreeDlgBar.Create(this, IDD_TREE_DLG,
CBRS_LEFT, IDD_TREE_DLG)" as shown in the following. The first parameter is a pointer
to the parent window upon which the dialog bar should be docked, the second parameter is the
resource ID, the third parameter denotes the alignment style of the dialog bar, and the last parameter is
the control ID of the dialog bar; here, the resource and control share the same ID.

Two examples of the OnCreate() function are provided in the following: (1) a simplified
version, for clarity reasons, involving the provided toolbar (IDR_MAINFRAME) and status
bar, and the new CDialogBar-based "m_TreeDlgBar" Tree View dialog bar (IDD_TREE_DLG)
of a bare implementation, and (2) the more complicated current Diagram Eng application
version, including the provided toolbars, the Common Blocks (IDR_TB_COMMON_BLOCKS) and
Common Operations (IDR_TB_COMMON_OPS) toolbars, and the new Tree View dialog bar
(IDD_TREE_DLG). The code to be inserted at steps 8 and 9 is shown in boldface.

```
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
if (CMDIFrameWnd::OnCreate(lpCreateStruct) == -1)
return -1;
if (!m_wndToolBar.CreateEx(this, TBSTYLE_FLAT, WS_CHILD | WS_VISIBLE |
CBRS_TOP |
CBRS_GRIPPER | CBRS_TOOLTIPS | CBRS_FLYBY | CBRS_SIZE_DYNAMIC) ||
!m_wndToolBar.LoadToolBar(IDR_MAINFRAME))
{
TRACE0("Failed to create toolbarn");
return -1; // fail to create
}
if (!m_wndStatusBar.Create(this) ||
!m_wndStatusBar.SetIndicators,
sizeOf(indicators)/sizeof(UINT)))
{
TRACE0("Failed to create status barn");
return -1; // fail to create
}
```

```
// -- STEP 8: CONVERSION of CDialog to CDialogBar
if(!m_TreeDlgBar.Create(this, IDD_TREE_DLG, CBRS_LEFT, IDD_TREE_DLG))
```