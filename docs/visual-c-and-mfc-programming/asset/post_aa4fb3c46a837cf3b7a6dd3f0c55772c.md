
```
void SetRange(int nMin, int nMax, BOOL bRedraw = FALSE);
```

The nMin and the nMax arguments hold the lowest and the highest respective values of the control. Here is an example:

```
BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Slider.SetRange(0, 50);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

If the control is already functioning and you want to know its limit values, you can call the CSliderCtrl::GetRange() method whose syntax is:

```
void GetRange(int& nMin, int& nMax) const;
```

This method returns two values, namely the lowest value, as nMin, and the highest value, as nMax.

Once the minimum and maximum values have been set, the user can slide the thumb to select a value or a range. This value is what mostly interests you. While sliding the thumb, the value of the slider is called its position. At startup or at any time, you can set a specific position for the thumb. This can be done by calling the CSliderCtrl::SetPos() method. Its syntax is:

```
void SetPos(int nPos);
```

The nPos argument holds the new position of the slider. Here is an example:

```
BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Slider.SetRange(0, 50);
    m_Slider.SetPos(32);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

The value specified using the SetPos() method should be in the range nMax – nMin of the SetRange() method. If there is a possibility that this value is outside the valid range, you can call the CSliderCtrl::VerifyPos() method to check it. Its syntax is:

```
void VerifyPos();
```

When the position of the thumb has change and you want to find out what it is, call the CSliderCtrl::GetPos() method whose syntax is:

```
int GetPos() const;
```

If the slider control was specified to let the user select a range, you can define your own selected range at any time by calling the **CSliderCtrl::SetSelection()** method. Its syntax is:

```
void SetSelection(int nMin, int nMax);
```

When calling this method, make sure you specify the nMin and the nMax values so that this nMin is greater than the minimum value of the slider and this nMax is less than the highest possible value of the slider. Furthermore, the value of this nMin must be less than that of nMax. This relationship can be illustrated as follows:

Minimum <= nMin < nMax <= Maximum

Here is an example:

```
BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Slider.SetRange(0, 50);
    m_Slider.SetPos(32);
    m_Slider.SetSelection(22, 42);

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_555_0.png)

If a selected range has been performed on the slider, if you want to get the minimum and the maximum values of the selection, you can call the **CSliderCtrl::GetSelection()** method whose syntax is:

```
void GetSelection(int& nMin, int& nMax) const;
```

This method returns two values, the minimum as nMin and the maximum as nMax.

If the slider control is configured to display ticks, you can specify their frequency with a call to the **CSliderCtrl::SetTicFreq()** method. Its syntax is:

```
void SetTicFreq(int nFreq);
```

## Practical Learning: Using Track Bar Events

- 1. In the OnInitDialog event of the dialog class, set the range of values of the slider to 0 to 9 and the frequency of its ticks to:

```
m_CarSlider.SetRange(1, 10);
m_CarSlider.SetTicFreq(1);

} return TRUE; // return TRUE unless you set the focus to a control
```

- 2. Test the application and return to MSVC

## 17.3.5 Slider Events

On its own, the slider controls can send three notification messages:

- The NM_OUTOFMEMORY message is sent when the slider has run out of memory and could not complete a task
- The NM_RELEASECAPTURE message is sent when the user releases the mouse on the slider
- The NM_CUSTOMDRAW message is used if you want to draw something on the slider or you want to customize the appearance of the slider beyond what Visual C++ proposes

For its functionality, the slider highly relies on its parent. When the user clicks the thumb or any part of the slider, which causes it to slide, a scroll event is fired. If the slider is horizontal, the CWnd::OnHScroll() event is sent. If the slider is vertical, the CWnd::OnVScroll() event is sent.

## Practical Learning: Scrolling a Slider Control

- 1. Change the OnPaint() event of the dialog class as follows:

```
void CCarInventoryDlg::OnPaint()
{
    int CurPos = m_CarSlider.GetPos() - 1;
    CBitmap Bmp;
    Bmp.LoadBitmap(Car[CurPos].CarPicture);
    m_Make.Format("%s", Car[CurPos].Make);
    m_Model.Format("%s", Car[CurPos].Model);
    m_Year.Format("%d", Car[CurPos].CarYear);
    m_Doors.Format("%d", Car[CurPos].Doors);
    m_Picture.SetBitmap(Bmp);
    UpdateData(FALSE);
}
...
```

- 2. Using either the ClassWizard (MSVC 6) or the Messages button for the dialog, generate the WM_HSCROLL message and implement it as follows:

```
void CSlider1Dlg::OnHScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
    // TODO: Add your message handler code here and/or call default
    Invalidate();
    CDialog::OnHScroll(nSBCode, nPos, pScrollBar);
}
```

- 3. Test the application

![](img/8d750926e7c1e0d6ded8725292a4384d_557_0.png)

- 4. Return to MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_558_0.png)

## Chapter 18:
Progress-Based Controls

- Timers
- Progress Controls
- Progress Bars
- Scroll Bars
- Flat Scroll Bars

### 18.1 Timers

### 18.1.1 Overview

A timer is a non-spatial object that uses recurring lapses of time from a computer or from your application. To work, every lapse of period, the control sends a message to the operating system. The message is something to the effect of “I have counted the number of lapses you asked me to count”.

As opposed to the time set on your computer, a timer is partly but greatly under your control. Users do not see nor use a timer as a control. As a programmer, you decide if, why, when, and how to use this control.

## Practical Learning: Introducing the Timer Control

- 1. Start MSVC and create a new project named RandShapes
- 2. Create it as a Dialog Based application with no About box
- 3. Delete the TODO line, the OK, and the Cancel buttons
- 4. Set the Border style to None
- 5. In the header file of the dialog box, declare two integer variables named DlgWidth and DlgHeight

```
public:
   int DlgWidth;
   int DlgHeight;
};
```

- 6. To make the dialog box occupy the whole screen when it comes up, change the OnInitDialog() event as follows:

```
BOOL CRandShapesDlg::OnInitDialog()
{
   CDialog::OnInitDialog();

   // Set the icon for this dialog.  The framework does this automatically
   //  when the application's main window is not a dialog
   SetIcon(m_hIcon, TRUE);  // Set big icon
   SetIcon(m_hIcon, FALSE); // Set small icon

   // TODO: Add extra initialization here
   DlgWidth = GetSystemMetrics(SM_CXSCREEN);
   DlgHeight = GetSystemMetrics(SM_CYSCREEN);

   SetWindowPos(&wndTopMost, 0, 0, DlgWidth, DlgHeight, SWP_SHOWWINDOW);

   return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 7. Because you cannot close System Menu-less window, to make sure you can close it by moving the mouse, generate the WM_MOUSEMOVE message for the dialog box and implement its OnMouseMove() event as follows:

```
void CRandShapesDlg::OnMouseMove(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    static int MoveCounter = 0;

    if (MoveCounter >= 20 )
    {
        DestroyWindow();
        MoveCounter++;
    }

    CDialog::OnMouseMove(nFlags, point);
}
```

- 8. To change the background of the dialog box to black, change the OnPaint() event as follows:

```
void CRandShapesDlg::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    CRect ScreenRect;

    GetClientRect(&ScreenRect);
    CBrush BrushBlack(RGB(0, 0, 0));
    CBrush *pOldBrush = dc.SelectObject(&BrushBlack);
    dc.Rectangle(ScreenRect);
    dc.SelectObject(pOldBrush);

    if (IsIconic())
    {
        SendMessage(WM_ICONERASEBKGND,
                    reinterpret_cast<WPARAM>(dc.GetSafeHdc()), 0);

        // Center icon in client rectangle
        int cxIcon = GetSystemMetrics(SM_CXICON);
        int cyIcon = GetSystemMetrics(SM_CYICON);
        CRect rect;
        GetClientRect(&rect);
        int x = (rect.Width() - cxIcon + 1) / 2;
        int y = (rect.Height() - cyIcon + 1) / 2;

        // Draw the icon
        dc.DrawIcon(x, y, m_hIcon);
    }
    else
        CDialog::OnPaint();
}
```

- 9. Test the application and return to MSVC

- 10. To hide the cursor, at the end of the OnInitDialog() event, just before the return line, call the ShowCursor() function with a FALSE argument.

### 18.1.2 The Timer Control

Unlike most other controls, the MFC timer has neither a button to represent it nor a class.
To create a timer, you simply call the CWnd::SetTimer() method. Its syntax is:
