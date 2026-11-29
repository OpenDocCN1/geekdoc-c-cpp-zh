
```
Car[4].CarPicture = IDB_MARQUIS;

Car[5].Make = "Mercury";
Car[5].Model = "Mystique";
Car[5].CarYear = 2000;
Car[5].Doors = 4;
Car[5].CarPicture = IDB_MYSTIQUE;

Car[6].Make = "Lincoln";
Car[6].Model = "Navigator";
Car[6].CarYear = 2003;
Car[6].Doors = 5;
Car[6].CarPicture = IDB_NAVIGATOR;

Car[7].Make = "Nissan";
Car[7].Model = "Sentra";
Car[7].CarYear = 1997;
Car[7].Doors = 2;
Car[7].CarPicture = IDB_SENTRA;

Car[8].Make = "Ford";
Car[8].Model = "Focus";
Car[8].CarYear = 2002;
Car[8].Doors = 4;
Car[8].CarPicture = IDB_FOCUS;

Car[9].Make = "Kia";
Car[9].Model = "Sephia";
Car[9].CarYear = 2003;
Car[9].Doors = 4;
Car[9].CarPicture = IDB_SEPHIA;

return TRUE; // return TRUE unless you set the focus to a control
}
```

- 20. To display default values in the dialog box, on top of its OnPaint() event, type the following:

```
void CCcarInventory1Dlg::OnPaint()
{
    CBitmap Bmp;

    Bmp.LoadBitmap(Car[0].CarPicture);

    m_Make.Format("%s", Car[0].Make);
    m_Model.Format("%s", Car[0].Model);
    m_Year.Format("%d", Car[0].CarYear);
    m_Doors.Format("%d", Car[0].Doors);
    m_Picture.SetBitmap(Bmp);
    UpdateData(FALSE);

    if (IsIconic())
    {
        ...
    }
}
```

- 21. Test the application:

![](img/8d750926e7c1e0d6ded8725292a4384d_549_0.png)

- 22. Close it and return to MSVC

## 17.3.2 Slider Creation

To provide a slider to an application, from the Controls toolbox, click the Slider button and click the desired area on the dialog box or the form.

To programmatically create a slider, declare a pointer to CSliderCtrl using the new operator. To initialize the control, call its Create() method. Here is an example:

```
BOOL CDlgSlide::OnInitDialog()
{
	CDialog::OnInitDialog();

	// TODO: Add extra initialization here
	CSliderCtrl *TrackBar = new CSliderCtrl;

	TrackBar->Create(WS_CHILD | WS_VISIBLE,
		CRect(15, 20, 222, 50), this, 0x14);

	return TRUE; // return TRUE unless you set the focus to a control
	// EXCEPTION: OCX Property Pages should return FALSE
}
```

## Practical Learning: Creating a Slider

- 1. On the Controls toolbar, click the Slider button and click in lower-left section of the dialog box

![](img/8d750926e7c1e0d6ded8725292a4384d_550_0.png)

- 2. Save All

## 17.3.3 Slider Properties

After placing a slider control on a form or other host, by default, it assumes a horizontal position. If you want a vertical slider, change the value of the Orientation property. If you were dynamically creating the control, its default orientation would be horizontal whose style is TBS_HORZ. If you want a vertical slider, apply the TBS_VERT style:

```
BOOL CDlgSlide::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CSliderCtrl *Taskbar = new CSliderCtrl;

    Taskbar->Create(WS_CHILD | WS_VISIBLE | TBS_VERT,
                    CRect(20, 20, 50, 250), this, 0x14);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

The new slider appears as one line, horizontal or vertical, that guides the user with the area to slide the thumb. When sliding the thumb along the line, the user can set only the value where the thumb is positioned. Alternatively, if you want the user to be able to select a range of values instead of just a value, at design time, you can set the Enable Selection property to True. This is equivalent to adding the TBS_ENABLESELECTION style. A slider equipped with this style displays a 3D “whole” in the body of the slider:

![](img/8d750926e7c1e0d6ded8725292a4384d_550_1.png)

The selection area allows the user to select a range of values.

The thumb of a slider can assume one of three shapes. By default, it appears as a rectangular box. Alternatively, you can convert one of its shorter borders to appear as an arrow. The shape of the thumb is controlled at design time by the Point property. Its default value is Both, which gives it a rectangular shape. You can get this same shape by omitting or adding the TBS_BOTH value.

For a horizontal slider, you can make the thumb’s arrow point to the left by changing the Point property to TopLeft. If the slider were horizontal, this Point value would orient the thumb arrow to the top:

![](img/8d750926e7c1e0d6ded8725292a4384d_551_0.png)

To make the thumb of a dynamically created horizontal slider point up, add the TBS_TOP. If the slider is vertical, to point its thumb to the left, add the TBS_LEFT style to it.

If you want the thumb to point down for a horizontal slider, set the Point property to Bottom/Right. This same value would make the thumb of a vertical slider point to the right direction:

![](img/8d750926e7c1e0d6ded8725292a4384d_551_1.png)

To point the thumb up for a horizontal slider you are programmatically creating, add the TBS_BOTTOM. For the thumb of a vertical slider to point right, add the TBS_RIGHT to it.

If you want to guide the user with some ticks on the control, at design time, set the Tick Marks property to True. If you are dynamically creating the slider and you want it to display ticks, simply adding the either the TBS_VERT or the TBS_HORZ style equips the slider with ticks. If you do not want to display the ticks at all, at design time, clear the Tick Marks property or set its value to False.

The ticks are positioned on the side the thumb is pointing. If the slider is created with the Both value for the Point property or the TBS_BOTH style, the ticks would appear on both sides of the thumb.

The thumb of a slider is used to scroll from one minimum value to another. The range of these extreme values can be divided in regular increments that can further guide the user with value selection. To display where these increments are set, at design time, set the Auto Ticks property to True or add the TBS_AUTOTICKS style:

![](img/8d750926e7c1e0d6ded8725292a4384d_552_0.png)

## Practical Learning: Designing a Track Bar

- 1. While the slider control is selected on the dialog box, on the Properties window, change its ID to IDC_SLIDER
- 2. Check its Auto Ticks check box or set it to True
- 3. Check its Tick Marks check box or set it to True
- 4. Set its Point property to Top/Left

![](img/8d750926e7c1e0d6ded8725292a4384d_552_1.png)

- 5. Set to True the Tooltips property of the slider control
- 6. Add a Control variable for the slider and name it m_CarSlider
- 7. Test the application and return to MSVC

## 17.3.4 Slider Methods

As seen earlier, the slider control is based on the **CSliderCtrl** class. Therefore, we saw that we can dynamically create a slider by declaring pointer to **CSliderCtrl** and call its **Create()** method to initialize it. Once a slider has been designed and received the desired style, you can programmatically use it and provide the necessary feedback to the user.

A slider is a control that provides a range of values between which the user can navigate using the control's thumb or by clicking on the slider's line. Usually, the first aspect you may need to configure on your control is to specify its limit values. To specify the minimum value of a slider control, you can call the **CSliderCtrl::SetRangeMin()** method. Its syntax is:

```
void SetRangeMin(int nMin, BOOL bRedraw = FALSE);
```

The nMin value is the new minimum value that the slider can assume. The control is typically redrawn once the new value has been set. If you do not want the control to be redrawn, pass a second argument with the **FALSE** value. If the lowest value of the control has already been set and you want to find out what that value is, you can call the **CSliderCtrl::GetRangeMin()** method. Its syntax is:

```
int GetRangeMin() const;
```

This method simply returns the lowest value that the slider can assume when the user has dragged the thumb to the extreme left or bottom.

To set the highest value of a slider control, you can call the **CSliderCtrl::SetRangeMax()** method. Its syntax is:

```
void SetRangeMax(int nMax, BOOL bRedraw = FALSE);
```

The nMax argument holds the new maximum value for the control. Here is an example:

```
BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Slider.SetRangeMin(0);
    m_Slider.SetRangeMax(50);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

If the maximum value of the control had previously been set, you can find it out by calling the **CSliderCtrl::GetRangeMax()** method. Its syntax is:

```
int GetRangeMax() const;
```

This method returns the highest value that the slider control can have.

To set both the minimum and the maximum values of the slider with one line of code, you can call the **CSliderCtrl::SetRange()** method. Its syntax is:
