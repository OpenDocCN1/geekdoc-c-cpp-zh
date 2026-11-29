
- 3. Close it and return to MSVC

## 18.4 Scroll Bars

### 18.4.1 Introduction

A scroll bar is a control that allows the user to navigate a document in two directions along a control by clicking an arrow. This control can assume one of two directions: horizontal or vertical. For its functionality, a scroll bar is made of three parts:

- An arrow on each side of the control: up and down pointing for a vertical scroll bar, or left and right pointing for a horizontal scroll bar
- A thumb
- A scrolling region

![](img/8d750926e7c1e0d6ded8725292a4384d_576_1.png)

To use the scroll bar, the user can click one of the arrows. This action moves the thumb towards the arrow being clicked. Another way to use a scroll bar is to click and hold the thumb, then slide in the desired direction. Yet another technique the user can apply consists of clicking in the scrolling region.

### 18.4.2 Creating Scroll Bars on Views and Dialog Boxes

A scroll bar is usually applied in one of two scenarios. On a document, the view can be equipped with one or two scroll bars. A vertical scroll bar can be positioned to the right side of the view and associated with the frame. Such a scroll bar allows the user to navigate up and down if the view cannot completely display its document. Here is an example of a vertical scroll bar on Notepad:

![](img/8d750926e7c1e0d6ded8725292a4384d_577_0.png)

To provide this scroll bar, create the frame with the WS_VSCROLL style. Here is an example:

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
    public:
        CMainFrame()
        {
            // Create the window's frame
            Create(NULL, "Windows Application",
                   WS_OVERLAPPEDWINDOW | WS_VSCROLL,
                   CRect(120, 100, 420, 320));
        }
};

class CSimpleApp : public CWinApp
{
    public:
        BOOL InitInstance()
        {
            m_pMainWnd = new CMainFrame();
        }
};
```

```
// Show the window
m_pMainWnd->ShowWindow(SW_SHOW);
m_pMainWnd->UpdateWindow();

return TRUE;

};
```

```
CSimpleApp theApp;
```

![](img/8d750926e7c1e0d6ded8725292a4384d_578_0.png)

To equip your frame with a horizontal scroll bar, create it with the WS_HSCROLL style:

```
class CMainFrame : public CFrameWnd
{
public:
    CMainFrame()
    {
        // Create the window's frame
        Create(NULL, "Windows Application",
            WS_OVERLAPPEDWINDOW | WS_HSCROLL,
            CRect(120, 100, 420, 320));
    }
};
```

![](img/8d750926e7c1e0d6ded8725292a4384d_578_1.png)

To get both scroll bars, combine both styles:

```
class CMainFrame : public CFrameWnd
{
public:
    CMainFrame()
    {
        // Create the window's frame
        Create(NULL, "Windows Application",
            WS_OVERLAPPEDWINDOW |
            WS_VSCROLL | WS_HSCROLL,
            CRect(120, 100, 420, 320));
    }
};
```

Suppose you created your application using AppWizard. If you created a CView-based application, to add a vertical scroll bar, in your `CView::PreCreateWindow()` event, add the WS_VSCROLL style to the CREATESTRUCT object. Here is an example:

```
BOOL CFrame3View::PreCreateWindow(CREATESTRUCT& cs)
{
    // Keep the existing styles but add the WS_VSCROLL value
    cs.style |= WS_VSCROLL;

    return CView::PreCreateWindow(cs);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_579_0.png)

In the same way, you can add only the `WS_HSCROLL` value to get only the horizontal scroll bar:

```
BOOL CFrame3View::PreCreateWindow(CREATESTRUCT& cs)
{
    // Keep the existing styles but add the WS_VSCROLL value
    cs.style |= WS_HSCROLL;

    return CView::PreCreateWindow(cs);
}
```

If you want both scroll bars, combine both the WS_VSCROLL and the WS_HSCROLL values:

```
BOOL CFrame3View::PreCreateWindow(CREATESTRUCT& cs)
{
    // Keep the existing styles but add the WS_VSCROLL value
    cs.style |= WS_VSCROLL | WS_HSCROLL;
    return CView::PreCreateWindow(cs);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_580_0.png)

If you are creating a dialog box and you want to equip it with a vertical scroll bar, at design time, set its Vertical Scroll property to True:

![](img/8d750926e7c1e0d6ded8725292a4384d_580_1.png)

To equip the dialog box with only a horizontal scroll bar, set its Horizontal Scroll property to True. In the same way, to provide both scroll bars to a dialog box, set both properties to True:

![](img/8d750926e7c1e0d6ded8725292a4384d_580_2.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_581_0.png)

### Practical Learning: Introducing Scroll Bar Controls

- 1. Start a new MFC Application named **Previewer**

- 2. Create it as Dialog Based without an About Box

- 3. Move the OK and the Cancel buttons to the bottom section of the dialog box

- 4. Add a Picture control ![](image) and draw a rectangle on the top left section of the dialog box. Change the Picture's ID to **IDC_PREVIEW**

![](img/8d750926e7c1e0d6ded8725292a4384d_581_2.png)

- 5. Add a CStatic Control Variable for the picture control and name it **m_Preview**

- 6. In the header file of the dialog, declare three integer variables named ColorRed, ColorGreen, and ColorBlue

- 7. Also, declare a member function of type **void** and named **PaintPreviewArea**

```
private:
    int ColorRed;
    int ColorGreen;
    int ColorBlue;
public:
    void PaintPreviewArea(void);
};
```

- 8. Implement the method as follows:

```
void CPreviewerDlg::PaintPreviewArea(void)
{
    CClientDC dc(this);
```

```
CRect RectPreview;
// Create a brush to use
CBrush BrushColor(RGB(ColorRed, ColorGreen, ColorBlue));
// Get the location and dimensions of the picture control
m_Preview.GetWindowRect(&RectPreview);
// Select the brush
CBrush *pOldBrush = dc.SelectObject(&BrushColor);
// Use the client coordinates
ScreenToClient(&RectPreview);
// Draw or update the background of the picture control
dc.Rectangle(&RectPreview);
// Restore the previous brush
dc.SelectObject(pOldBrush);
}
```

- 9. In the source file, initialize each member variable with 192

```
CPreviewerDlg::CPreviewerDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CPreviewerDlg::IDD, pParent)
{
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);

	ColorRed = 192;
	ColorGreen = 192;
	ColorBlue = 192;
}
```

- 10. Save All

### 18.4.3 Creating a Scroll Bar Control

The scroll bars we have added to the view classes above are inherently provided by the operating system and can sometimes transparently added to a view of an application with little of your intervention. Alternatively, Visual C++ provides two scroll bar controls you can add to a dialog box or a form and positioned anywhere you judge necessary.

To add a vertical scroll bar control to a dialog box or a form on the design time, on the Controls toolbar, click the Vertical Scroll Bar button and click an area on the host. In the same way, to add a horizontal scroll bar control, on the Controls toolbar, click the Horizontal Scroll Bar button and click the body of dialog box or that of the form.

After adding the control, it assumes a default size. You can resize it as you would do with any other control. Here is an example:

![](img/8d750926e7c1e0d6ded8725292a4384d_583_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_583_1.png)

To dynamically create a scroll bar control, declare a pointer to CScrollBar using the new operator and call its Create() method to initialize it. Here is an example:

```
class CScrollingDlg : public CDialog
{
    // Construction
    public:
        CScrollingDlg(CWnd* pParent = NULL); // standard constructor
        virtual ~CScrollingDlg();

        ...

    // Implementation
    protected:
        // Generated message map functions
        //{{AFX_MSG(CScrollingDlg)
        virtual BOOL OnInitDialog();
        //}}AFX_MSG
        DECLARE_MESSAGE_MAP()

    private:
        CScrollBar *Scroller;
};

...

// ScrollingDlg.cpp : implementation file
//

#include "stdafx.h"
#include "Frame3.h"
#include "ScrollingDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CScrollingDlg dialog
```
