
## 14.2.2 The Client Area

Besides the identifier, we learned that, to create a control, you must provide it with “physical” presence. If you add the control visually, it assumes the position where you place it. If you are programmatically creating the control, you must know how much space its parent window is making available to its children before even deciding about its location and dimensions.

To provide its parental support to the child controls, the parent window allocates an amount of space in a rectangular shape called the client area:

![](img/8d750926e7c1e0d6ded8725292a4384d_424_0.png)

The controls you add are confined to the client area offered by the parent window. After visually adding a control to a parent window, it assumes a location and takes some dimensions in this area. The origin of the rectangular client area is on the upper-left corner of the parent window. The horizontal measurements move from the origin to the right. The vertical measurements move from the origin to the bottom:

![](img/8d750926e7c1e0d6ded8725292a4384d_424_1.png)

A control can be added only in the client area. To find out how much room a parent window is making available to its children, that is, to get the dimensions (and screen location) of the client area, you can call the CWnd::GetClientRect() member function. Its syntax is:

```
void GetClientRect(LPRECT lpRect) const;
```

This member function takes as argument a RECT or CRect variable and stores the location and dimension of the client rectangular area in it. In the following example, the GetClientRect() function is called to get the dimensions of the view's client area of a frame-based application and use the resulting rectangle to paint that area:

```
void CView1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // TODO: Add your message handler code here
    CRect Recto;
    CBrush SelectedBrush(SelectedColor);
    CPen SelectedBlue(PS_SOLID, 1, SelectedColor);

    GetClientRect(&Recto);
    CBrush *pOldBrush = dc.SelectObject(&SelectedBrush);
    CPen *pOldPen = dc.SelectObject(&SelectedBlue);

    dc.Rectangle(Recto);

    dc.SelectObject(pOldBrush);
    // Do not call CView::OnPaint() for painting messages
}
```

Once the control is already positioned on the client area, to get its location and dimensions, you can call the CWnd::GetWindowRect() method. Here is an example:

```
void CTabDlg::OnBtnInfo()
{
    // TODO: Add your control notification handler code here
    CRect Recto;
    char LocDim[80];

    m_Panel.GetWindowRect(&Recto);

    sprintf(LocDim, " - Panel Information \\nLeft: %d,"
                    "\\nTop: %d,\\nWidth: %d,\\nHeight: %d",
                    Recto.left, Recto.top, Recto.Width(), Recto.Height());

    MessageBox(LocDim);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_425_0.png)

### Practical Learning: Using the Client Area

- 1. Open the Geometry application you were working on earlier
- 2. Open the Quadrilateral.cpp source file and change its OnPaint() event as follows:

```
void CQuadrilateral::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    CRect Recto;
    // Create a light green brush
    CBrush BrushLightGreen(RGB(212, 235, 235));
    // Create a navy pen
    CPen PenNavy(PS_SOLID, 1, RGB(0, 0, 128));
    // Create a green brush
    CBrush BrushGreen(RGB(100, 175, 180));
    // Create a dark green pen
    CPen PenGreen(PS_SOLID, 2, RGB(0, 115, 115));
    // Get the location and dimensions of the client rectangle
    GetClientRect(&Recto);
    // Select the light green brush
    CBrush *pOldBrush = dc.SelectObject(&BrushLightGreen);
    // Select the navy pen
    CPen *pOldPen = dc.SelectObject(&PenNavy);
    // Draw a rectangular shape on the left side of the property page
    dc.Rectangle(0, 0, 162, Recto.Height());
    // Select the green brush
    pOldBrush = dc.SelectObject(&BrushGreen);
    // Select the dark green pen
    pOldPen = dc.SelectObject(&PenGreen);
    // Draw the square
    dc.Rectangle(40, 40, 120, 100);
    // Draw the rectangle
    dc.Rectangle(20, 170, 140, 240);
    // Set the back mode to transparent for the text
    dc.SetBkMode(TRANSPARENT);
    // Display initiative labels
    dc.TextOut(60, 105, "Square");
    dc.TextOut(45, 250, "Rectangle");
    // Restore the old GDI tools
    dc.SelectObject(pOldPen);
    dc.SelectObject(pOldBrush);
    if (IsIconic())
    {
    SendMessage(WM_ICONERASEBKGND,
    reinterpret_cast<WPARAM>(dc.GetSafeHdc()), 0);
    }
    /* Center icon in client rectangle
    int cxIcon = GetSystemMetrics(SM_CXICON);
    int cyIcon = GetSystemMetrics(SM_CYICON);
    CRect rect;
    GetClientRect(&rect);
    int x = (rect.Width() - cxIcon + 1) / 2;
    int y = (rect.Height() - cyIcon + 1) / 2;
```

```
// Draw the icon
dc.DrawIcon(x, y, m_hIcon);
}
else
{
    CPropertyPage::OnPaint();
}
```

- 3. Test the application:

![](img/8d750926e7c1e0d6ded8725292a4384d_427_0.png)

- 4. Close the application and return to MSVC

## 14.2.3 The Screen and Client Coordinates

When calling either the **GetClientRect()** or the **GetWindowRect()** methods to get the location and the dimensions of a control or another object, it is important to know the origin of the produced rectangle. By default, the rectangle returned by the **GetWindowRect()** method called by a control has its origin on the top left corner of the monitor and not on the top-left corner of the parent window. Consider the following event. It gets the location and dimensions of a control and stores them in a **CRect** variable. Then it paints a rectangle (it is supposed to paint the control) located on, and equal to the dimensions of, the control:

```
void CTabDlg::OnBtnInfo()
{
    // TODO: Add your control notification handler code here
    CRect Recto;

    m_Panel.GetWindowRect(&Recto);

    CClientDC dc(this);
    CBrush BlueBrush(RGB(0, 128, 192));

    CBrush *pOldBrush = dc.SelectObject(&BlueBrush);
    dc.Rectangle(Recto);
}
```

```
dc.SelectObject(pOldBrush);
}
```

After executing the program and moving the dialog box somewhere to the middle center of the screen and clicking the button, the result is as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_428_0.png)

After moving the dialog box close to the top-left section of the screen and clicking the button again, the result is the following:

![](img/8d750926e7c1e0d6ded8725292a4384d_428_1.png)

This demonstrates that, although the control is a child of the dialog box, the rectangle returned by the GetWindowRect() method is based on the screen and not the client coordinates of the parent window. This is not an anomaly. It is purposely done so you can specify what origin you want to consider.

As seen in previous lessons, the origin of the screen is positioned on the top-left corner of the monitor. This is referred to as, or is said that the location uses, screen coordinates. The origin of a client area is placed on its top-left corner. This is referred to as, or is said that the location uses, client coordinates. For example, the origin used by the above GetWindowRect() method is based on the screen. If you want the rectangle resulting from a call to either the GetClientRect() or the GetWindowRect() methods to be based on the client area (on client coordinates) of the control that called it, you can transfer the origin from the screen to the client. This is conveniently done with a call to the CWnd::ClientToScreen() method. It is overloaded as follows:

```
void ClientToScreen(LPPOINT lpPoint) const;
void ClientToScreen(LPRECT lpRect) const;
```

If the location you had requested is a point, pass its POINT or its CPoint variable to the ClientToScreen() method. If the value you requested is a rectangle, pass its RECT or its CRect variable. Here is an example:

```
void CTabDlg::OnBtnInfo()
{
    // TODO: Add your control notification handler code here
}
```
