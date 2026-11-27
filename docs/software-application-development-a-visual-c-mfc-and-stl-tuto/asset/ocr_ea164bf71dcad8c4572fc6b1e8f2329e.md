The ValidateModel() function should be added to the CSystemModel class, so too the functions that this member calls to perform all the necessary model validation. Hence, add the following functions to the CSystemModel class with the prototypes as indicated and edit the code as shown in the following sections.

+   1. void CSystemModel::ValidateModel(void)
+   2. int CSystemModel::ValidateModelBlocks(void)
+   3. int CSystemModel::ValidateModelBlockPorts(void)
+   4. int CSystemModel::ValidateModelConnections(void)

```
void CSystemModel::ValidateModel()
{
    int i;

    int error1 = 0;    // error in model blocks: (0) no error,
                       // (1) error
    int error2 = 0;    // error in model ports: (0) no error,
                       // (1) error
    int error3 = 0;    // error in mode connections: (0) no error,
                       // (1) error
    int n_flashes = 3; // no. of times red flashes after black
    int n_its;         // no. of loop iterations as a fn of n_flashes
    BOOL bkged_erase = TRUE; // specifies whether the background is to be
                             // erased
    CString sMsg;      // string to be displayed
    CString sMsgTemp;  // temp string
    DWORD nMilliSec = 200; // 32 bit unsigned integer: no. of milliseconds
    UINT nType = MB_OK;  // style of msg. box
    UINT nIDhelp = 0;    // help context ID for the msg
    CDiagramEngDoc *pDoc = GetDocumentGlobalFn(); // declare pDoc to be a
    ptr to CDiagramEngDoc.

    // -- VALIDATE SYSTEM MODEL
    error1 = ValidateModelBlocks();
    error2 = ValidateModelBlockPorts();
    error3 = ValidateModelConnections();

    // -- INFORM USER OF END OF BUILD MODEL STAGE
    if((error1 == 1) || (error2 == 1) || (error3 == 1))
    {
        sMsgTemp.Format("\n WARNING!: Build model process ending. \n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n Please take note of errors flashing in red. \n");
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDhelp);
    }
    // -- FLASH MODEL BUILD ERRORS
    n_its = n_flashes*2 + 1;
    for(i=1; i<n_its; i++)
    {
        if(i$2 == 1)
        {
            SetModelStatusFlag(0); // results in ModelErrorPenColor()
                                   // leaving pen_color unchanged: black by default.
        }
        else if(i$2 == 0)
```