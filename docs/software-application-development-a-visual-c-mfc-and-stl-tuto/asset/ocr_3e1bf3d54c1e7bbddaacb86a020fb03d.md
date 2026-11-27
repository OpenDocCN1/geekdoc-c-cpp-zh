# 9.3.13.5 Add Functionality to Initialize Variables

The common member variables of the CTransferFnBlock and CTransferFnBlockDialog classes are “m_strNumerCoeffs” and “m_strDenomCoeffs”. Initialize these variables in the CTransferFnBlock constructor as shown in the following code.

```
```cpp
CTransferFnBlock::CTransferFnBlock(CSystemModel *pParentSystemModel,
    CPoint blk_posn, EBlockShape e_blk_shape):
    CBlock(pParentSystemModel, blk_posn, e_blk_shape)
{
    ...
    // Init. the CString member vars.
    m_strNumerCoeffs = "0 2 1";
    m_strDenomCoeffs = "0 3 2 1";
    ...
}
```
```

# 9.3.13.6 Add the Overriding BlockDlgWndParameterInput() Function

Add a public member function to the CTransferFnBlock class with prototype, void CTransferFnBlock::BlockDlgWndParameterInput(void), and edit the function as shown in the following code. The header file for the CTransferFnBlockDialog class is required by the CTransferFnBlock function, hence, add #include "TransferFnBlockDialog.h", at the top of the “Blk.cpp” source file.

```
```cpp
void CTransferFnBlock::BlockDlgWndParameterInput()
{
    CString sMsg;
    UINT nType = MB_OK;    // style of msg. box
    UINT nIDHelp = 0;    // help context ID for the msg.

    // Create a dialog object. of class CTransferFnBlockDialog : public CDialog
    CTransferFnBlockDialog oDlg;

    // Set the dialog class vars using the block class vars
    oDlg.m_strNumerCoeffs = m_strNumerCoeffs;
    oDlg.m_strDenomCoeffs = m_strDenomCoeffs;

    // Return val of DoModal() fn of ancestor class CDialog is checked to
    // determine which btn was clicked.
    if(IDG_DoModal() == IDOK)
    {
        // Assign CTransferFnBlockDialog variable values to
        // CTransferFnBlock variable values.
        m_strNumerCoeffs = oDlg.m_strNumerCoeffs;
        m_strDenomCoeffs = oDlg.m_strDenomCoeffs;

        // Print msg with variable value.
        sMsg.Format("\n CTransferFnBlock::BlockDlgWndParameterInput(),
        m_strNumerCoeffs = %s, m_strDenomCoeffs = %s\n",
        m_strNumerCoeffs, m_strDenomCoeffs);
        AfxMessageBox(sMsg, nType, nIDHelp);
    }
}
```
```