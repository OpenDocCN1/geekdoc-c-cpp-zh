
The developer will have noticed the call to ConstructBlock() called upon the pointer-to-CDiagramEngDoc, "pDoc". Hence, add a public member function to the CDiagramEngDoc class with the prototype, int CDiagramEngDoc::ConstructBlock(EBlockType e_block_type), and edit it as shown in the following to use a switch statement to call the appropriate block construction function. At present, no blocks are actually constructed (the calls are commented out), but this will be completed in a following chapter.

```
int CDiagramEngDoc::ConstructBlock(EBlockType e_block_type)
{
    // General ConstructBlock() fn which calls specific block
    // construction fns.
    CString sMsg; // string to be displayed
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.

    // -- Display a msg. box
    sMsg.Format("\n CDiagramEngDoc::ConstructBlock() \\n\\n");
    AfxMessageBox(sMsg, nType, nIDhelp);

    // -- Filter out the appro. partic. block construction fn. to be called
    switch(e_block_type)
    {
    case eConstBlock:
        //ConstructConstantBlock();
        break;

    case eDerivativeBlock:
        //ConstructDerivativeBlock();
        break;

    case eDivideBlock:
        //ConstructDivideBlock();
        break;

    case eGainBlock:
        //ConstructGainBlock();
        break;

    case eIntegratorBlock:
        //ConstructIntegratorBlock();
        break;

    case eLinearFnBlock:
        //ConstructLinearFnBlock();
        break;

    case eOutputBlock:
        //ConstructOutputBlock();
        break;

    case eSignalGenBlock:
        //ConstructSignalGeneratorBlock();
        break;

    case eSubsysBlock:
        //ConstructSubsystemBlock();
        break;

    case eSubsysInBlock:
        //ConstructSubsystemInBlock();
        break;

    case eSubsysOutBlock:
        //ConstructSubsystemOutBlock();
        break;

    case eSumBlock:
        //ConstructSumBlock();
        break;

    case eTransferFnBlock:
        //ConstructTransferFnBlock();
        break;

    default:
        // Inform user of switch default
        sMsg.Format("\n CDiagramEngDoc::ConstructBlock(): switch default\n\r");
        AfxMessageBox(sMsg, nType, nIDhelp);
        break;

    return 0; // return int for error checking
    }
}
```

Finally, in the CBlockLibDlg::OnBlocklibdlgBtnAddallblocks() function given earlier, the calls to CDiagramEngDoc::ConstructBlock() are made via the pointer-to-CDiagramEngDoc, "pDoc". Now, the View class function, CDiagramEngView::GetDocument(), returns a pointer to CDiagramEngDoc, but unfortunately this cannot be called from within the CBlockLibDlg function, OnBlocklibdlgBtnAddallblocks(). So a new global function needs to be manually inserted to return a pointer to CDiagramEngDoc, yielding a pointer to the active document in a similar manner to the View class version, CDiagramEngView::GetDocument(). Hence, perform the following:

- 1. Add a new function prototype in the "DiagramEngDoc.h" header file after the CDiagramEngDoc class definition: CDiagramEngDoc* GetDocumentGlobalFn(void).
- 2. Place the actual function in the "DiagramEngDoc.cpp" source file, after the ConstructBlock() function as shown in the following.

```
CDiagramEngDoc* CDiagramLibGlobalFn::GetDocumentGlobalFn(void)
{
    // Get a pointer to the main frame window
    CMDIFrameWnd *pFrame = (CMDIFrameWnd*)AfxGetApp()->m_pMainWnd;

    // Get the active MDI child window.
    CMDIChildWnd *pChild = (CMDIChildWnd*)pFrame->GetActiveFrame();

    // Get the active document associated with the active child window
    CDiagramEngDoc *pDoc = (CDiagramEngDoc*)pChild->GetActiveDocument();

    // Return the pdoc
    if(pDoc != NULL)
        return pDoc;

    // If pDoc == NULL then it would have already been returned, otherwise return NULL.
    return NULL;
}
```

The GetDocumentGlobalFn() returns the address of the active document that contains the complete data structure for a system model, including its list of blocks and connections. The first line gets a pointer to the Main frame window and assigns it to the pointer-to-CMDIFrameWnd, "pFrame". Then, using this pointer, a pointer to the active MDI Child window, "pChild", is obtained via the call to GetActiveFrame(). The active document associated with the active Child window is then retrieved using the "pChild" pointer and the call to GetActiveDocument() and is assigned to the pointer-to-CDiagramEngDoc, "pDoc". Finally, if "pDoc" is not NULL, it is returned; otherwise, NULL is explicitly returned.

Note that instead of using AfxGetApp()->m_pMainWnd given earlier, the alternative theApp.m_pMainWnd could have been used. However, in this case, the application, "theApp", would need to be accessed from within the "DiagramEngDoc.cpp" file, although it is declared in the "DiagramEng.cpp" file. Hence, if this is preferred (and here it is not implemented), place the statement "extern CDiagramEngApp theApp;" at the top of the "DiagramEngDoc.cpp" file, as follows, to allow its use within the GetDocumentGlobalFn().

```
// theApp needs to be accessed from within the DiagramEngDoc.cpp file,
// although it's declared in the DiagramEng.cpp file.
// It is used in the fn GetDocumentGlobalFn() below.
extern CDiagramEngApp theApp;
```

This global GetDocumentGlobalFn() will be used extensively throughout the project, since on numerous occasions, CDiagramEngDoc functions are required to be called from outside of CDiagramEngView functions, within which CDiagramEngView::GetDocument() could otherwise be called.

## 2.6.5.3 Uncheck All Blocks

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
    m_bChkBoxSumBlock = FALSE;
    m_bChkBoxTransferFnBlock = FALSE;
    UpdateData(FALSE); // FALSE => var vals updated to the dlg. wnd.
} // DiagramEng (end)
```

## 2.7 ADD FUNCTIONALITY TO THE COMMON BLOCKS TOOLBAR BUTTONS

Now that functionality has been added for the OnBlocklibDlgBtnAddallblocks() method, a similar internal operation needs to be added for functions associated with the common blocks toolbar buttons: i.e., on button selection, the button-based event-handler function is called, and the appropriate EBlockType enumerated value is set and the ConstructBlock() function called to construct the block. An example of this is shown in the following for the Derivative block of the Continuous Blocks group: the remaining event-handler functions may be edited in a similar manner.

```
void CDiagramEngDoc::OnBlocksCtsDerivative()
{
// TODO: Add your command handler code here

// DiagramEng (start)
//AfxMessageBox("\n CDiagramEngDoc::OnBlocksCtsDerivative()\n", MB_OK, 0);

// Invoke a general block creation fn passing an enum EBlockType var.
EBlockType e_block_type = eDerivativeBlock; // enum block type
defined in DiagramEngDoc.cpp
ConstructBlock(e_block_type);
} // DiagramEng (end)
```

## 2.8 SUMMARY

The Application Wizard [1] is used to set up an MFC-based MDI Windows application, named DiagramEng. Menus are added to the GUI to allow selection of operations relating to the underlying document. A Common Operations toolbar and a Common Blocks toolbar are set up under the default toolbar, and event-handler functions are associated with the toolbar buttons and corresponding menu entries. A Block Library Dialog window is constructed in preparation for adding a selection of blocks to the model, and variables are attached to the controls of the dialog window. A ConstructBlock() function is added that will ultimately invoke the constructor of the appropriate derived-block class to construct a model block: this function is called from OnBlocklibDlgBtnAddallblocks() and the event-handler functions for the Common Blocks toolbar buttons. An important global function named GetDocumentGlobalFn() is introduced, which allows a pointer-to-CDiagramEngDoc to be obtained from a scope outside the View class: the View class has its own GetDocument() function to retrieve a pointer-to-CDiagramEngDoc.

## REFERENCES

- 1. The Microsoft Visual C++® 6.0, Microsoft® Visual Studio™ 6.0 Development System, Professional Edition, Microsoft Corporation, 1998.
- 2. Chapman, D., Teach Yourself Visual C++ 6 in 21 Days, Sams Publishing, Indianapolis, IN, 1998.
- 3. Microsoft Developer Network Library Visual Studio 6.0, Microsoft® Visual Studio™ 6.0 Development System, Microsoft Corporation, 1998.
