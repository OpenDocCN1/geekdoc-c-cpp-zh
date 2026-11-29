![](bbox=[0.292, 0.092, 0.722, 0.318])

+   5. After testing the spin buttons, close the dialog box and return to MSVC

+   6. Now we will implement an exercise that exploits the pNMHDR argument of the UDN_DELTAPOS message. Create a new Dialog-based application named SpinEvent without the About Box

+   7. Delete the TODO line

+   8. Change the caption of the Cancel button to Close

+   9. Add an Edit Box control ![ab|] to the top-left section of the dialog box and change its ID to IDC_EDIT

+   10. Add a Spin button ![spin icon] to the right side of the edit box and change only its ID to IDC_SPIN

![](bbox=[0.292, 0.525, 0.565, 0.64])

+   11. Add a Control variable for the edit box and name it m_Edit

+   12. Add a Control variable for the spin button and name it m_Spin

+   13. As done in the previous exercise, fire the UDN_DELTAPOS event for the spin button.

+   14. Change the OnInitDialog event of the dialog box and implement the event of the UDN_DELTAPOS message as follows:

```
BOOL CSpinEventDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);            // Set big icon
    SetIcon(m_hIcon, FALSE);           // Set small icon

    // TODO: Add extra initialization here
    m_Spin.SetRange(12, 185);
}
```