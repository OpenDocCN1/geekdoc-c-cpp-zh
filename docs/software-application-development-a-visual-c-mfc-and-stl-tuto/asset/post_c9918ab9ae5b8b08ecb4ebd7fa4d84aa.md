
TABLE 9.23 Signal Generator Block Dialog Window Controls

| Object | Property | Setting |
| :--- | :--- | :--- |
| Group Box | ID | ID_SIGNALGEN_BLK_DLG_GB_PARAS |
| Static Text | Caption | Signal Generator Function Parameters |
| Static Text | ID | ID_SIGNALGEN_BLK_DLG_TXT_FN |
| Static Text | Caption | Function Type: |
| Static Text | ID | ID_SIGNALGEN_BLK_DLG_TXT_AMP |
| Static Text | Caption | Amplitude: |
| Static Text | ID | ID_SIGNALGEN_BLK_DLG_TXT_FREQ |
| Static Text | Caption | Frequency: |
| Static Text | ID | ID_SIGNALGEN_BLK_DLG_TXT_PHASE |
| Static Text | Caption | Phase: |
| Static Text | ID | ID_SIGNALGEN_BLK_DLG_TXT_UNITS |
| Static Text | Caption | Domain Units: |
| Combo Box | ID | ID_SIGNALGEN_BLK_DLG_CB_FN |
| | Data | Random
Sine
Square |
| Combo Box | ID | ID_SIGNALGEN_BLK_DLG_CB_UNITS |
| | Data | Hz
rad/s |
| Edit Box | ID | ID_SIGNALGEN_BLK_DLG_EB_AMP |
| Edit Box | ID | ID_SIGNALGEN_BLK_DLG_EB_FREQ |
| Edit Box | ID | ID_SIGNALGEN_BLK_DLG_EB_PHASE |
| Button | ID | ID_SIGNALGEN_BLK_DLG_BTN_OK |
| | Default button | Unchecked |
| | Caption | &OK |
| Button | ID | IDCANCEL |
| | Caption | &Cancel |

FIGURE 9.11 SignalGeneratorBlockDialog window showing the controls as specified in Table 9.23.

![](img/6111abe16905abce988c6281cdf49178_271_0.png)

| Control | Variable Name | Category | Type |
| :--- | :--- | :--- | :--- |
| ID_SIGNALGEN_BLK_DLG_CB_FN | m_strFnType | Value | CString |
| ID_SIGNALGEN_BLK_DLG_EB_AMP | m_dAmplitude | Value | double |
| ID_SIGNALGEN_BLK_DLG_EB_FREQ | m_dFrequency | Value | double |
| ID_SIGNALGEN_BLK_DLG_EB_PHASE | m_dPhase | Value | double |
| ID_SIGNALGEN_BLK_DLG_CB_UNITS | m_strUnits | Value | CString |

| Object | ID | Class | COMMAND Event Handler |
| :--- | :--- | :--- | :--- |
| OK button | ID_SIGNALGEN_BLK_DLG_BTN_OK | CSignalGeneratorBlockDialog | OnSignalGeneratorBlkDlgBtnOk() |
| Cancel button | IDCANCEL (default) | CDialog | OnCancel() |

## 9.3.8.4 Add Functionality to the Dialog Window Buttons

The two buttons for the IDD_SIGNALGEN_BLK_DLG dialog window are OK and Cancel. Add an event-handler function for the OK button as shown in Table 9.25. Leave the current event-handler function for the Cancel button, since this already calls the CDialog::OnCancel() function, so no new code is required. Edit the OnSignalGeneratorBlkDlgBtnOk() function as shown in the following code.

```
void CSignalGeneratorBlockDialog::OnSignalGeneratorBlkDlgBtnOk()
{
    // TODO: Add your control notification handler code here
    // Diagram Eng(start)
    //AfxMessageBox("\n CSignalGeneratorBlockDialog::OnSignalGeneratorBlkDlgBtnOk()"\n, MB_OK, 0);
    // Update variable values with the Dlg Wnd control values
    UpdateData(TRUE);
    // Close the dialog wnd with OnOK()
    OnOK();
    // Diagram Eng (end)
}
```

## 9.3.8.5 Add Functionality to Initialize Variables

The common member variables of the CSignalGeneratorBlock and CSignalGeneratorBlockDialog classes are "m_strFnType", "m_dAmplitude", "m_dFrequency", "m_dPhase", and "m_strUnits". Initialize these variables in the CSignalGeneratorBlock constructor as shown in the following code.

```
CSignalGeneratorBlock::CSignalGeneratorBlock(CSysModel *pParentSystemModel, CPoint blk_posn, EBlockShape e_blk_shape): CBlock(pParentSystemModel, blk_posn, e_blk_shape)
```

```
{
// Init. member vars.
m_strFnType = "Sine";
m_dAmplitude = 1.0;
m_dFrequency = 1.0;
m_dPhase = 0.0;
m_strUnits = "rad/s";
...
}
```

## 9.3.8.6 Add the Overriding BlockDlgWndParameterInput() Function

Add a public member function to the CSignalGeneratorBlock class with prototype, void CSignalGeneratorBlock::BlockDlgWndParameterInput(void), and edit the function as shown in the following code. The header file for the CSignalGeneratorBlockDialog class is required by the CSignalGeneratorBlock function; hence, add #include "SignalGeneratorBlockDialog.h" at the top of the "Block.cpp" source file.

```
void CSignalGeneratorBlock::BlockDlgWndParameterInput()
{
    CSignalGeneratorBlockDlg dlg; // string to be displayed
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.

    // Create a dialog object. of class CSignalGeneratorBlockDialog :
    public CDialog
    CSignalGeneratorBlockDialog oDlg;

    // Set the dialog class vars using the block class vars
    oDlg.m_strFnType = m_strFnType;
    oDlg.m_dAmplitude = m_dAmplitude;
    oDlg.m_dFrequency = m_dFrequency;
    oDlg.m_dPhase = m_dPhase;
    oDlg.m_strUnits = m_strUnits;

    // Return val of DoModal() fn of ancestor class CDialog is checked to
    determine which btn was clicked.
    if(oDlg.DoModal() == IDOK)
    {
        // Assign CSignalGeneratorBlockDialog variable values to
        CSignalGeneratorBlock variable values.
        m_strFnType = oDlg.m_strFnType;
        m_dAmplitude = oDlg.m_dAmplitude;
        m_dFrequency = oDlg.m_dFrequency;
        m_dPhase = oDlg.m_dPhase;
        m_strUnits = oDlg.m_strUnits;

        // Print msg with variable value.
        sMsg.Format("\n CSignalGeneratorBlock::BlockDlgWndParameterInput(),
        m_strFnType = %s\n, m_strFnType);
        AfxMessageBox(sMsg, nType, nIDHelp);
    }
}
```

## 9.3.9 SUBSYSTEM BLOCK DIALOG

The following six steps indicate how dialog-window-based functionality is implemented for the Subsystem block and involves two key classes: CSubsystemBlock and CSubsystemBlockDialog.

### 9.3.9.1 Insert a New Dialog Window and Add Controls

Insert a new resource: set the ID of the dialog to IDD_SUBSYS_BLK_DLG and the caption to SubsystemBlockDialog. Leave the OK and Cancel buttons on the dialog. Add controls as provided in Table 9.26 and place them on the dialog window as shown in Figure 9.12.

### 9.3.9.2 Attach a Class to the Dialog Window

Select the IDD_SUBSYS_BLK_DLG resource from the ResourceView tab on the Workspace pane to show the corresponding dialog window in the editor area and right click on the dialog box to

| Object | Property | Setting |
| :--- | :--- | :--- |
| Group Box | ID | ID_SUBSYS_BLK_DLG_IN |
| | Caption | SubsystemIn Parameters |
| Group Box | ID | ID_SUBSYS_BLK_DLG_OUT |
| | Caption | SubsystemOut Parameters |
| Static Text | ID | ID_SUBSYS_BLK_DLG_TXT_INPUT |
| Static Text | Caption | Name of Input Port: |
| | ID | ID_SUBSYS_BLK_DLG_TXT_OUTPUT |
| Static Text | Caption | Name of Output Port: |
| Edit Box | ID | ID_SUBSYS_BLK_DLG_EB_INPUT |
| Edit Box | ID | ID_SUBSYS_BLK_DLG_EB_OUTPUT |
| Button | ID | ID_SUBSYS_BLK_DLG_BTN_OK |
| | Default button | Unchecked |
| | Caption | &OK |
| Button | ID | IDCANCEL |
| | Caption | &Cancel |

![](img/6111abe16905abce988c6281cdf49178_274_0.png)

FIGURE 9.12 SubsystemBlockDialog window showing the controls as specified in Table 9.26.

| Control | Variable Name | Category | Type |
| :--- | :--- | :--- | :--- |
| ID_SUBSYSTEM_BLK_DLG_EB_INPUT | m_strInputPortName | Value | CString |
| ID_SUBSYSTEM_BLK_DLG_EB_OUTPUT | m_strOutputPortName | Value | CString |

invoke the ClassWizard. The Adding a Class message box appears: create a new class with the name CSubsystemBlockDialog and base class CDialog.

### 9.3.9.3 Attach Variables to the Dialog Window Controls

Open the ClassWizard, select the Member Variables tab, choose the class name to be CSubsystemBlockDialog, select the ID of the control to which a variable should be added, click Add Variable, and specify the details as shown in Table 9.27.

Change the existing CSubsystemBlock character array placeholder variables "port_signal_Label_1" and "port_signal_Label_2" to CString variables "m_strInputPortName" and "m_strOutputPortName", respectively. In addition, remove the two integer variables "port_number_Label_1" and "port_number_Label_2". The variables in the CSubsystemBlock and CSubsystemBlockDialog classes share the same names for convenience.

### 9.3.9.4 Add Functionality to the Dialog Window Buttons

The two buttons for the IDD_SUBSYSTEM_BLK_DLG dialog window are OK and Cancel. Add an event-handler function for the OK button as shown in Table 9.28. Leave the current event-handler function for the Cancel button, since this already calls the CDialog::OnCancel() function, so no new code is required. Edit the OnSubsystemBlkDlgBtnOk() function as shown in the following.

```
void CSubsystemBlockDialog::OnSubsystemBlkDlgBtnOk()
{
  // TODO: Add your control notification handler code here
  // DiagramEng (start)
  //AfxMessageBox("\n CSubsystemBlockDialog::OnSubsystemBlkDlgBtnOk()\n", MB_OK, 0) ;
  // Update variable values with the DlgWnd control values
  UpdateData(TRUE) ;
  // Close the dialog wnd with OnOK()
  OnOK() ;
  // DiagramEng (end)
}
```

| Object | ID | Class | COMMAND Event Handler |
| :--- | :--- | :--- | :--- |
| OK button | ID_SUBSYSTEM_BLK_DLG_BTN_OK | CSubsystemBlockDialog | OnSubsystemBlkDlgBtnOk() |
| Cancel button | IDCANCEL (default) | CDialog | OnCancel() |
