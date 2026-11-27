# 12.3.9 STEP 9: ADD SUPPORT FOR DYNAMIC DOCKING AND RESIZING OF THE CDialogBar INSTANCE

The bar style and dynamic docking of the CDialogBar may be set using SetBarStyle() and EnableDocking(), respectively, as shown in the following code. However, if permanent docking is desired, then these lines may be commented out. Note that this addition should be inserted at the end of the CMainFrame::OnCreate() function as shown earlier.

```
// -- Step 9: CONVERSION of CDialog to CDialogBar
m_treeDlgBar.SetBarStyle(m_wndToolBar.GetBarStyle() | CBRS_TOOLTIPS |
CBRS_FLYBY | CBRS_SIZE_DYNAMIC);
m_treeDlgBar.EnableDocking(CBRS_ALIGN_ANY);
DockControlBar( &m_treeDlgBar );
```

# 12.4 RESETTING THE APPROPRIATE DIALOG

Finally, upon compiling the code, an error occurred in the OnEditAddMultipleBlocks() function, which was originally bound to the button-click event for the button (ID_EDIT_ADD_MULTI_BLOCKS) placed on the toolbar (IDR_TB_COMMON_OPS) resource. The error reads:

> "... error C2039: 'DoModal' : is not a member of 'CTreeDialog' ..."
> "... see declaration of 'CTreeDialog' ..."

The OnEditAddMultipleBlocks() function contains a CTreeDialog instance, "oDlg", and DoModal() is called upon the CDialog-based resource as shown in bold in the following "else if(display_item == 2)" conditional section.

```
void CDiagramEngDoc::OnEditAddMultipleBlocks()
{
// TODO: Add your command handler code here
// DiagramEng (start)
// Local var declaration
int display_item = 2; // used to display msg box or dlg wnd.
// Display a msg
if(display_item == 0)
{
AfxMessageBox("\n CDiagramEngDoc::OnEditAddMultipleBlocks()\n",
MB_OK, 0);
}
else if(display_item == 1)
{
CBlockLibDlg oDlg; // create a dlg obj. of class CBlockLibDlg :
public CDialog
// Return val of DoModal() fn of ancestor class CDialog is
checked to determine which btn was clicked.
if(oDlg.DoModal() == IDOK)
{
//AfxMessageBox("\n CDiagramEngDoc::OnEditAddMultipleBlocks()
\n", MB_OK, 0);
}
}/*else if(display_item == 2)
```