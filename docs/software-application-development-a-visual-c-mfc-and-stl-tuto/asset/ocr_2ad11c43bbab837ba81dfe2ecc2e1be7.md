# TABLE 9.18
Dialog Window Controls, Variable Name, Category, and Type for the IDD_LINEARFN_BLK_DLG Resource

| Control | Variable Name | Category | Type |
|---|---|---|---|
| ID_LINEARFN_BLK_DLG_EB_TINIT | m_dTimeInit | Value | double |
| ID_LINEARFN_BLK_DLG_EB_TFINAL | m_dTimeFinal | Value | double |
| ID_LINEARFN_BLK_DLG_EB_VINIT | m_dValueInit | Value | double |
| ID_LINEARFN_BLK_DLG_EB_DERIV | m_dDerivative | Value | double |

"m_dValueInit", and "m_dTimeInit", respectively. In addition, a new private double variable should be added to the CLinearFnBlock class, i.e., "m_dTimeFinal"; this holds the final time value at which the signal is considered to act. The variable names of the CLinearFnBlockDialog class are the same as those of the CLinearFnBlock class for convenience.

# 9.3.6.4 Add Functionality to the Dialog Window Buttons

The two buttons for the IDD_LINEARFN_BLK_DLG dialog window are OK and Cancel. Add an event-handler function for the OK button as shown in Table 9.19. Leave the current event-handler function for the Cancel button, since this already calls the CDialog::OnCancel() function, so no new code is required. Edit the OnLinearFnBlkDlgBtnOk() function as shown in the following.

```
void CLinearFnBlockDialog::OnLinearFnBlkDlgBtnOk()
{
    // TODO: Add your control notification handler code here

    // DiagramEng (start)

    //AfxMessageBox("\n CLinearFnBlockDialog::OnLinearFnBlkDlgBtnOk
    ()"\n", MB_OK, 0);

    // Update variable values with the Dlg Wnd control values
    UpdateData(TRUE);

    // Close the dialog wnd with OnOK()
    OnOK();

    // DiagramEng (end)
}
```

# TABLE 9.19
Objects, IDs, Class, and Event-Handler Functions for the Linear Function Block Dialog Buttons

| Object | ID | Class | COMMAND Event Handler |
|---|---|---|---|
| OK button | ID_LINEARFN_BLK_DLG_BTN_OK | CLinearFnBlockDialog | OnLinearFnBlkDlgBtnOk() |
| Cancel button | IDCANCEL (default) | CDialog | OnCancel() |