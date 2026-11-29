
![](img/8d750926e7c1e0d6ded8725292a4384d_571_0.png)

- 4. Close it and return to MSVC

## 18.3 Progress Bars

### 18.3.1 Introduction

Besides the Progress control, Visual C++ provides two other progress-oriented controls: the Microsoft Progress Control Version 5.0 and the Microsoft Progress Control Version 6.0 with the main difference on their ability to assume one or two orientations.

### Practical Learning: Introducing Progress Bars

- 1. Start a new MFC Application named BodyMonitor and create it as Dialog Based
- 2. Delete the TODO line and move the buttons to the bottom section of the dialog

### 18.3.2 Creating Progress Bars

To add a progress bar to your application, from the Insert ActiveX Control dialog box, select the desired one. For this lesson, because everything available in Version 5.0 is also available in Version 6.0, we will use the later.

After adding a progress bar to a parent window, it assumes a horizontal display. This is controlled by the Orientation property (not available in Version 5.0) whose default value is 0 – ccOrientationHorizontal. If you want the progress bar to be vertical, change this property to a 1 – ccOrientationVertical value.

The range of values that a progress bar can assume is set using the Min property for the minimum value and the Max field for the highest value.

### Practical Learning: Creating Progress Bars

- 1. Right-click anywhere on the dialog box and click Insert ActiveX Control
- 2. In the ActiveX Control list of the Insert ActiveX Control dialog box, click Microsoft ProgressBar Control, version 6.0 and click OK

![](img/8d750926e7c1e0d6ded8725292a4384d_572_0.png)

- 3. Using the Properties window, change its Orientation property to 1 – ccOrientationVertical

- 4. On the dialog box, right-click the ProgressBar and click Copy. Right-click anywhere on the dialog box and click Paste many times until you get 10 ProgressBar controls

- 5. Design the dialog box as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_572_1.png)

- 6. Change the IDs of the top Static Text controls and Add a CString Value Variable for each. Also, set the IDs of the ProgressBar controls and add a Control Variable for each as follows:

| Control | ID to Set | Caption | Align Text | Control Variable | Value Variable |
|---|---|---|---|---|---|
| Static Text | IDC_VAL_BLOOD | 000 | Center | | m_ValBlood |
| Static Text | IDC_VAL_HEART | 000 | Center | | m_ValHeart |
| Static Text | IDC_VAL_KIDNEY | 000 | Center | | m_ValKidney |
| Static Text | IDC_VAL_BRAIN | 000 | Center | | m_ValBrain |
| Static Text | IDC_VAL_LLUNG | 000 | Center | | m_ValLLung |
| Static Text | IDC_VAL_RLUNG | 000 | Center | | m_ValRLung |
| Static Text | IDC_VAL_PANCREAS | 000 | Center | | m_ValPancreas |
| Static Text | IDC_VAL_LIVER | 000 | Center | | m_ValLiver |
| Static Text | IDC_VAL_BLADDER | 000 | Center | | m_ValBladder |
| Static Text | IDC_VAL_STOMACH | 000 | Center | | m_ValStomach |
| ProgressBar | IDC_PRGR_BLOOD | | | | m_Blood |
| ProgressBar | IDC_PRGR_HEART | | | | m_Heart |
| ProgressBar | IDC_PRGR_KIDNEY | | | | m_Kidney |
| ProgressBar | IDC_PRGR_BRAIN | | | | m_Brain |
| ProgressBar | IDC_PRGR_LLUNG | | | | m_LLung |
| ProgressBar | IDC_PRGR_RLUNG | | | | m_RLung |
| ProgressBar | IDC_PRGR_PANCREAS | | | | m_Pancreas |
| ProgressBar | IDC_PRGR_LIVER | | | | m_Liver |
| ProgressBar | IDC_PRGR_BLADDER | | | | m_Bladder |
| ProgressBar | IDC_PRGR_STOMACH | | | | m_Stomach |

- 7. Using the Resource Symbols dialog box, add ten new identifiers as IDT_BLOOD, IDT_HEART, IDT_KIDNEY, IDT_BRAIN, IDT_LLUNG, IDT_RLUNG, IDT_PANCREAS, IDT_LIVER, IDT_BLADDER, and IDT_STOMACH Resource Symbols

![](img/8d750926e7c1e0d6ded8725292a4384d_573_0.png)

- 8. In the OnInitDialog() event of the dialog class, create the following timers and generate a random seed:

```
BOOL CBodyMonitorDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);  // Set big icon
    SetIcon(m_hIcon, FALSE); // Set small icon

    // TODO: Add extra initialization here
    SetTimer(IDT_BLOOD, 650, NULL);
    SetTimer(IDT_HEART, 200, NULL);
    SetTimer(IDT_KIDNEY, 450, NULL);
    SetTimer(IDT_BRAIN, 1000, NULL);
    SetTimer(IDT_LLUNG, 750, NULL);
    SetTimer(IDT_RLUNG, 850, NULL);
    SetTimer(IDT_PANCREAS, 800, NULL);
    SetTimer(IDT_LIVER, 1200, NULL);
    SetTimer(IDT_BLADDER, 550, NULL);
    SetTimer(IDT_STOMACH, 1500, NULL);

    srand(static_cast<unsigned>(time(NULL)));

    return TRUE; // return TRUE unless you set the focus to a control
}
```

- 9. Save All

### 18.3.3 Progress Bars Methods and Events

The values of a progress bar are float, unlike the progress control that mostly uses integers. To set the minimum value for the progress bar, call its SetMin() method. To set the maximum value, call the SetMax() method. These two methods expects a float number as argument. If these values have already been set, you can retrieve them by calling the GetMin() or the GetMax() methods respectively.

To set the initial value of the progress bar or to change its value any timer, you can call the SetValue() method. Also, at anytime, you can retrieve the position of the control by calling the GetValue() method.

Because the user cannot change the value of a progress bar, it does not fire value-related events. On the other hand, it provides you with the ability to do something when the user clicks or positions the mouse over the control. If you user simply positions the mouse or moves it on top of the progress bar, it fires the MouseMove() event. At the same time, if the user presses a mouse button on the progress bar, it fires the MouseDown() event. When the user releases the mouse, the MouseUp() event is sent. Clicking the progress bar causes it to fire the Click() event.

### Practical Learning: Using a ProgressBar Control

- 1. Generate a WM_TIMER message for the dialog box and implement it as follows:

```
void CBodyMonitorDlg::OnTimer(UINT nIDEvent)
{
    // TODO: Add your message handler code here and/or call default
    float Blood = static_cast<float>(rand() % 100);
    float Heart = static_cast<float>(rand() % 100);
    float Kidney = static_cast<float>(rand() % 100);
    float Brain = static_cast<float>(rand() % 100);
    float LeftLung = static_cast<float>(rand() % 100);
    float RightLung = static_cast<float>(rand() % 100);
    float Pancreas = static_cast<float>(rand() % 100);
    float Liver = static_cast<float>(rand() % 100);
    float Bladder = static_cast<float>(rand() % 100);
    float Stomach = static_cast<float>(rand() % 100);

    if (nIDEvent == IDT_BLOOD )
    {
        m_Blood.put_Value(Blood);
        // Make a sound if the value of the heart is too high
        if (Blood > 85 )
    }
    MessageBeep(MB_ICONEXCLAMATION);
    if(nIDEvent == IDT_HEART)
    {
        m_Heart.put_Value(Heart);
    }
    if(nIDEvent == IDT_KIDNEY)
    {
        m_Kidney.put_Value(Kidney);
    }
    if(nIDEvent == IDT_BRAIN)
    {
        m_Brain.put_Value(Brain);
    }
    if(nIDEvent == IDT_LLUNG)
    {
        m_LLung.put_Value(LeftLung);
    }
    if(nIDEvent == IDT_RLUNG)
    {
        m_RLung.put_Value(RightLung);
    }
    if(nIDEvent == IDT_PANCREAS)
    {
        m_Pancreas.put_Value(Pancreas);
    }
    if(nIDEvent == IDT_LIVER)
    {
        m_Liver.put_Value(Liver);
    }
    if(nIDEvent == IDT_BLADDER)
    {
        m_Bladder.put_Value(Bladder);
    }
    if(nIDEvent == IDT_STOMACH)
    {
        m_Stomach.put_Value(Stomach);
    }

    m_ValBlood.Format("%%.f%%", m_Blood.get_Value(), rand()%99);
    m_ValHeart.Format("%%.260", m_Heart.get_Value());
    m_ValKidney.Format("%%.f045", m_Kidney.get_Value());
    m_ValBrain.Format("%%-%%.f", m_Brain.get_Value());
    m_ValLLung.Format("%%-%%f%dd", m_LLung.get_Value(), 2+rand()%9);
    m_ValRLung.Format("%%.2631", m_RLung.get_Value());
    m_ValPancreas.Format("%%.2375", m_Pancreas.get_Value());
    m_ValLiver.Format("%%-1200", m_Liver.get_Value());
    m_ValBladder.Format("%%.247%N32", m_Bladder.get_Value());
    CString sCode;
    switch(rand()%3)
    {
    case 0:
        sCode.Format("%%s", "274");
        break;

    case 1:
        sCode.Format("%%s", "275");
        break;

    case 2:
        sCode.Format("%%s", "276");
        break;
    }

    m_ValStomach.Format("%%.f%s", m_Stomach.get_Value(), sCode);

    UpdateData(FALSE);

    CDialog::OnTimer(nIDEvent);
}
```

- 2. Test the application
