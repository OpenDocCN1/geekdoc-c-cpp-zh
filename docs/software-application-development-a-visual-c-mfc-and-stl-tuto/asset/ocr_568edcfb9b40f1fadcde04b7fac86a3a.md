derived block classes providing their own version of the function. Hence, make a comment in the function that the function is to be overridden; otherwise leave the function empty as shown in the following code.

```
void CBlock::BlockDlgWndParameterInput ()
{
    // VIRTUAL FN to be OVERRIDDEN by each DERIVED Block class.
    // THIS IS done, so the correct BlockDlgWndParameterInput() fn is
    // called,
    // based on the run time type of the ptr-to-CBlock, within the block
    // list.
}
```

Add a public member method to the CConstantBlock class with prototype: void CConstantBlock::BlockDlgWndParameterInput(void). A dialog window needs to be constructed within this function and displayed to allow the user to set the Constant block parameters. In fact the developer may like to make the function virtual, as a reminder that it is an overriding function, although this is not strictly required. Edit the CConstantBlock::BlockDlgWndParameterInput() function as shown in the following code. This will require the header file of the CConstantBlockDialog class to be included at the top of the “Block.cpp” source file, i.e., add #include “ConstantBlockDialog.h”.

```
void CConstantBlock::BlockDlgWndParameterInput ()
{
    CString sMsg;        // string to be displayed
    UINT nType = MB_OK;  // style of msg. box
    UINT nIDhelp = 0;    // help context ID for the msg.

    // Create a dig obj. of class CConstantBlockDialog : public CDialog
    CConstantBlockDialog odlg;

    // Set the dialog class vars using the block class vars
    odlg.m_strConstValue = m_strConstValue;

    // Return val of DoModal() fn of ancestor class CDialog is checked to
    // determine which btn was clicked.
    if (odlg.DoModal() == IDOK)
    {
        // Assign CConstantBlockDialog variable values to CConstantBlock
        // variable values.
        m_strConstValue = odlg.m_strConstValue;

        // Print msg with variable value.
        sMsg.Format("\n CConstantBlock::BlockDlgWndParameterInput(),
        string = %s\n", m_strConstValue);
        AfxMessageBox(sMsg, nType, nIDhelp);
    }
}
```

The developer will notice that first the CConstantBlock variable “m_strConstValue” is written to the CConstantBlockDialog variable which is then subsequently displayed. Then, in the conditional “if(odlg.DoModal() == IDOK)” section, the dialog window input, recorded in the CConstantBlockDialog “odlg.m_strConstValue” dialog window variable is assigned to the associated CConstantBlock-based “m_strConstValue” class variable.