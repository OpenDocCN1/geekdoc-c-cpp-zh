# TABLE 9.2 Constant Block Dialog Window Controls

| Object | Property | Setting |
|---|---|---|
| Static Text | ID | ID_CONSTANT_BLK_DLG_TXT |
| | Caption | Enter constant\\value/vector/matrix: |
| Edit Box | ID | ID_CONSTANT_BLK_DLG_VALUE |
| | Multiline | Checked |
| | Horizontal scroll | Checked |
| | Vertical scroll | Checked |
| | Want return | Checked |
| Button | ID | ID_CONSTANT_BLK_DLG_BTN_OK |
| | Caption | &OK |
| Button | ID | IDCANCEL |
| | Caption | &Cancel |

![](bbox=[0.305, 0.365, 0.69, 0.565])

FIGURE 9.1 ConstantBlockDialog window showing the controls as specified in Table 9.2.

![](bbox=[0.305, 0.625, 0.69, 0.775])

FIGURE 9.2 Adding a Class dialog window for the IDD_CONSTANT_BLK_DLG resource.

the ClassWizard. A message box appears (Figure 9.2) with the content: "IDD_CONSTANT_BLK_DLG is a new resource. Since it is a dialog resource you probably want to create a new class for it. You can also select an existing class." Create a new class with the name CConstantBlockDialog and base class CDialog.

# 9.3.1.3 Attach Variables to the Dialog Window Controls

Open the ClassWizard and select the Member Variables tab, select the class name to be CConstantBlockDialog, since variables to be added relate to dialog window controls. Select the