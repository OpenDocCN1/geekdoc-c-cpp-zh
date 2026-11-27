
```cpp
void CSumBlock::BlockDlgWndParameterInput()
{
    int n_inputs = 0; // number of input ports
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp string msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.

    // Create a dialog object. of class CSumBlockDialog : public CDialog
    CSumBlockDialog oDlg;

    // Set the dialog class var using the block class var
    oDlg.m_nInAddInputs = m_nInAddInputs;
    oDlg.m_nInSubtractInputs = m_nInSubtractInputs;

    // While less than two input ports get user input
    while(n_inputs < 2)
    {
        // Return val of DoModal() fn of ancestor class CDialog is
        // checked to determine which btn was clicked.
        if(oDlg.DoModal() == IDOK)
        {
            // Assign CSumBlockDialog variable values to CSumBlock
            // variable values.
            m_nInAddInputs = oDlg.m_nInAddInputs;
            m_nInSubtractInputs = oDlg.m_nInSubtractInputs;

            // Print msg with variable value.
            //sMsg.Format( "\n CSumBlock::BlockDlgWndParameterInput() ,
            m_nInAddInputs = %d, m_nInSubtractInputs = %d\n",
            m_nInAddInputs, m_nInSubtractInputs);
            //AfxMessageBox(sMsg, nType, nIDhelp);
        }
        // Check input for correctness and warn user if aprop.
        n_inputs = m_nInAddInputs + m_nInSubtractInputs;

        if(n_inputs < 2)
        {
            sMsgTemp.Format( "\n CSumBlock::BlockDlgWndParameter
            Input() \n" );
            sMsg += sMsgTemp;
            sMsgTemp.Format( " No. of input ports = %d\n", n_inputs);
            sMsg += sMsgTemp;
            sMsgTemp.Format( " Two or more input ports are required!\n" );
            sMsg += sMsgTemp;
            AfxMessageBox(sMsg, nType, nIDhelp);
            sMsg.Format( "" ); // reset the msg since within a while loop
        }
    }
}
```

## 9.3.13 TRANSFER FUNCTION BLOCK DIALOG

The following six steps indicate how dialog-window-based functionality is implemented for the Transfer Function block and involves two key classes: CTransferFnBlock and CTransferFnBlockDialog.

### 9.3.13.1 Insert a New Dialog Window and Add Controls

Insert a new dialog resource: set the ID of the dialog to IDD_TRANSFERFN_BLK_DLG and the caption to TransferFnBlockDialog. Leave the OK and Cancel buttons on the dialog. Add controls as provided in Table 9.38 and place them on the dialog window as shown on Figure 9.16.

The developer will notice that the numerator and denominator coefficients are to be specified in decreasing powers of s, where s = σ + jω is a complex variable used in the expression of the Laplace transform. L[f(t)] = F(s) = B(s)/A(s), of a time-dependent function, f(t), where B(s) and A(s) are polynomials in s [3]. The interested reader should consult the work of Ogata [3], Chapter 2, The Laplace Transform, for examples concerning finding the partial-fraction expansion and zeros, poles, and gain of B(s)/A(s) using MATLAB® [4].

### 9.3.13.2 Attach a Class to the Dialog Window

Select the IDD_TRANSFERFN_BLK_DLG resource from the ResourceView tab on the Workspace pane to show the corresponding dialog window in the editor area and right click on the dialog box to invoke the ClassWizard. The adding a Class message box appears: create a new class with the name CTransferFnBlockDialog and base class CDialog.

| Object | Property | Setting |
| :--- | :--- | :--- |
| Static Text | ID | ID_TRANSFERFN_BLK_DLG_TXT_NUMER |
| | Caption | Numerator coefficients (in decreasing powers of s): |
| Edit Box | ID | ID_TRANSFERFN_BLK_DLG_EB_NUMER |
| Static Text | ID | ID_TRANSFERFN_BLK_DLG_TXT_DENOM |
| | Caption | Denominator coefficients (in decreasing powers of s): |
| Edit Box | ID | ID_TRANSFERFN_BLK_DLG_EB_DENOM |
| Button | ID | ID_TRANSFERFN_BLK_DLG_BTN_OK |
| | Default button | Unchecked |
| | Caption | &OK |
| Button | ID | IDCANCEL |
| | Caption | &Cancel |

![](img/6111abe16905abce988c6281cdf49178_286_0.png)

FIGURE 9.16 TransferFnBlockDialog window showing the controls as specified in Table 9.38.

| Control | Variable Name | Category | Type |
| :--- | :--- | :--- | :--- |
| ID_TRANSFERFN_BLK_DLG_EB_NUMER | m_strNumerCoeffs | Value | CString |
| ID_TRANSFERFN_BLK_DLG_EB_DENOM | m_strDenomCoeffs | Value | CString |

### 9.3.13.3 Attach Variables to the Dialog Window Controls

Open the ClassWizard, select the Member Variables tab, choose the class name to be CTransferFnBlockDialog, select the ID of control to which a variable should be added, click Add Variable, and specify the details as shown in Table 9.39.

Add two new CString variables to the CTransferFnBlock class: "m_strNumerCoeffs" and "m_strDenomCoeffs" to hold the numerator and denominator coefficients, respectively. The existing, "numer_coeffs_vec" and "denom_coeffs_vec", pointer-to-double variables may be retained since they may be used later. The variables in the CTransferFnBlock and CTransferFnBlockDialog classes share the same names for convenience.

### 9.3.13.4 Add Functionality to the Dialog Window Buttons

The two buttons for the IDD_TRANSFERFN_BLK_DLG dialog window are OK and Cancel. Add an event-handler function for the OK button as shown in Table 9.40. Leave the current event-handler function for the Cancel button, since this already calls the CDialog::OnCancel() function, so no new code is required. Edit the OnTransferFnBlkDlgBtnOk() function as shown in the following.

```cpp
void CTransferFnBlockDialog::OnTransferFnBlkDlgBtnOk()
{
    // TODO: Add your control notification handler code here
    // DiagramEng (start)
    //AfxMessageBox("\n CTransferFnBlockDialog::OnTransferFnBlkDlgBtn
    Ok()\n", MB_OK, 0);
    // Update variable values with the Dlg Wnd control values
    UpdateData(TRUE);
    // Close the dialog wnd with OnOK()
    OnOK();
    // DiagramEng (end)
}
```

| Object | ID | Class | COMMAND Event Handler |
| :--- | :--- | :--- | :--- |
| OK button | ID_TRANSFERFN_BLK_DLG_BTN_OK | CTransferFnBlockDialog | OnTransferFnBlkDlgBtnOk() |
| Cancel button | IDCANCEL (default) | CDialog | OnCancel() |

### 9.3.13.5 Add Functionality to Initialize Variables

The common member variables of the CTransferFnBlock and CTransferFnBlockDialog classes are “m_strNumerCoeffs” and “m_strDenomCoeffs”. Initialize these variables in the CTransferFnBlock constructor as shown in the following code.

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

### 9.3.13.6 Add the Overriding BlockDlgWndParameterInput() Function

Add a public member function to the CTransferFnBlock class with prototype, void CTransferFnBlock::BlockDlgWndParameterInput(void), and edit the function as shown in the following code. The header file for the CTransferFnBlockDialog class is required by the CTransferFnBlock function, hence, add #include "TransferFnBlockDialog.h", at the top of the “Blk.cpp” source file.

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
    if(oDlg.DoModal() == IDOK)
    {
        // Assign CTransferFnBlockDialog variable values to
        // CTransferFnBlock variable values.
        m_strNumerCoeffs = oDlg.m_strNumerCoeffs;
        m_strDenomCoeffs = oDlg.m_strDenomCoeffs;

        // Print msg with variable value.
        sMsg.Format("\n CTransferFnBlock::BlockDlgWndParameterInput(), m_strNumerCoeffs = %s, m_strDenomCoeffs = %s\n", m_strNumerCoeffs, m_strDenomCoeffs);
        AfxMessageBox(sMsg, nType, nIDHelp);
    }
}
```
