The GetDocumentGlobalFn() returns the address of the active document that contains the complete data structure for a system model, including its list of blocks and connections. The first line gets a pointer to the Main frame window and assigns it to the pointer-to-CMDIFrameWnd, "pFrame". Then, using this pointer, a pointer to the active MDI Child window, "pChild", is obtained via the call to GetActiveFrame(). The active document associated with the active Child window is then retrieved using the "pChild" pointer and the call to GetActiveDocument() and is assigned to the pointer-to-CDiagramEngDoc, "pDoc". Finally, if "pDoc" is not NULL, it is returned; otherwise, NULL is explicitly returned.

Note that instead of using "AfxGetApp()"->m_pMainWnd" given earlier, the alternative "theApp.m_pMainWnd" could have been used. However, in this case, the application, "theApp", would need to be accessed from within the "DiagramEngDoc.cpp" file, although it is declared in the "DiagramEng.cpp" file. Hence, if this is preferred (and here it is not implemented), place the statement "extern CDiagramEngApp theApp"; at the top of the "DiagramEngDoc.cpp" file, as follows, to allow its use within the GetDocumentGlobalFn().

```
// theApp needs to be accessed from within the DiagramEngDoc.cpp file,
// although it's declared in the DiagramEng.cpp file.
// It is used in the fn GetDocumentGlobalFn() below.
extern CDiagramEngApp theApp;
```

This global GetDocumentGlobalFn() will be used extensively throughout the project, since on numerous occasions, CDiagramEngDoc functions are required to be called from outside of CDiagramEngView functions, within which CDiagramEngView::GetDocument() could otherwise be called.

# 2.6.5.3 Uncheck All Blocks

Finally, the last button event-handler function OnBlocklibdlgBtnUncheckallblocks() may be edited as shown in the following to reset all Boolean check boxes to the unchecked FALSE state and then UpdateData(FALSE) called to update the variable values to the dialog window controls.

```
void CBlockLibDlg::OnBlocklibdlgBtnUncheckallblocks()
{
    // TODO: Add your control notification handler code here

    // DiagramEng (start)

    //AfxMessageBox("\n CBlockLibDlg::OnBlocklibdlgBtnUncheckallblocks\n"); MB_OK; 0);

    // Mark all the check boxes as unchecked
    m_bChkBoxConstBlock = FALSE;
    m_bChkBoxDerivativeBlock = FALSE;
    m_bChkBoxDivideBlock = FALSE;
    m_bChkBoxGainInBlock = FALSE;
    m_bChkBoxIntegratorBlock = FALSE;
    m_bChkBoxLinearFnBlock = FALSE;
    m_bChkBoxOutputBlock = FALSE;
    m_bChkBoxSignalgenBlock = FALSE;
    m_bChkBoxSubsysBlock = FALSE;
    m_bChkBoxSubsysInBlock = FALSE;
    m_bChkBoxSubsysIn2Block = FALSE;
    m_bChkBoxSubsysOutBlock = FALSE;
    m_bChkBoxSubsysOut2Block = FALSE;
```