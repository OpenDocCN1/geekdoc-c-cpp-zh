
```
// Use a pointer to the window's frame for the application
// to use the window
CSimpleFrame * Tester = new CSimpleFrame ();
m_pMainWnd = Tester;

// Show the window
m_pMainWnd->ShowWindow(SW_SHOW);
m_pMainWnd->UpdateWindow();

return TRUE;
}
```

CSimpleApp theApp;

![](img/8d750926e7c1e0d6ded8725292a4384d_45_0.png)

Figure 24: Windows Application

- 4. Test the program
- 5. To close the window, click its system Close button X and return to MSVC
- 6. To provide a checking process with the CObject::AssertValid() method and to diagnosis services using the CObject::Dump() method, change the file as follows:

```
#include <afx.h>
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
public:
    CSimpleFrame();
}

#ifdef _DEBUG
    virtual void AssertValid() const;
    virtual void Dump(CDumpContext& dc) const;
#endif
};

struct CSimpleApp : public CWinApp
{
 BOOL InitInstance();
};

CSimpleFrame::CSimpleFrame()
{
 // Create the window's frame
 Create(NULL, "Windows Application");
}

// Frame diagnostics
#ifdef _DEBUG
void CSimpleFrame::AssertValid() const
{
 CFrameWnd::AssertValid();
}

void CSimpleFrame::Dump(CDumpContext& dc) const
{
 CFrameWnd::Dump(dc);
}
#endif // _DEBUG

BOOL CSimpleApp::InitInstance()
{
 CSimpleFrame *Tester = new CSimpleFrame();
 m_pMainWnd = Tester;

 m_pMainWnd->ShowWindow(SW_SHOW);
 m_pMainWnd->UpdateWindow();

 return TRUE;
}

CSimpleApp theApp;
```

- 7. Test the program and return to MSVC

## 2.2.3 Introduction to Macros

When creating objects that derive directly or indirectly from **CObject**, such as **CFrameWnd**, you should let the compiler know that you want your objects to be dynamically created. To do this, use the **DECLARE_DYNCREATE** and the **IMPLEMENT_DYNCREATE** macros. The **DECLARE_DYNCREATE** macro is provided in the class' header file and takes as argument the name of your class. An example would be **DECLARE_DYNCREATE(CTheFrame)**. Before implementing the class or in its source file, use the **IMPLEMENT_DYNCREATE** macro, passing it two arguments: the name of your class and the name of the class you derived it from.

We mentioned that, to access the frame, a class derived from **CFrameWnd**, from the application class, you must use a pointer to the frame's class. On the other hand, if you want to access the application, created using the **CWinApp** class, from the windows frame, you use the **AfxGetApp()** global function.

### Practical Learning: Creating a Simple Window

- 1. To use the dynamic macros, change the file as follows:

```
#include <afx.h>
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
public:
    CSimpleFrame();
    DECLARE_DYNCREATE(CSimpleFrame)

#ifdef _DEBUG
    virtual void AssertValid() const;
    virtual void Dump(CDumpContext& dc) const;
#endif
};

struct CSimpleApp : public CWinApp
{
    BOOL InitInstance();
};

IMPLEMENT_DYNCREATE(CSimpleFrame, CFrameWnd)

CSimpleFrame::CSimpleFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application");
}
...

CSimpleApp theApp;
```

- 2. Test the application and return to MSVC.

## 2.2.4 Windows Styles

Windows styles are characteristics that control such features as its appearance, its borders, its minimized, its maximized, or its resizing states, etc.

After creating a window, to display it to the user, you can apply the WS_VISIBLE style to it. Here is an example:

```
Create(NULL, "Windows Application", WS_VISIBLE);
```

The top side of a window has a long bar called the title bar. This is a section we referred to above and saw that it is used to display the name of the window. This bar is added with the WS_CAPTION value for the style argument. Here is an example:

```
Create(NULL, "Windows Application", WS_CAPTION);
```

![](img/8d750926e7c1e0d6ded8725292a4384d_48_0.png)

Figure 25: The Title Bar of a Frame

A window is identified by its size which can be seen by its borders. Borders are given to a window through the WS_BORDER value for the style. As you can see from the above window, using the WS_CAPTION style also gives borders to a window.

A shortcut to creating a window that has a caption and a border is done by using the WS_OVERLAPPED style:

```
Create(NULL, "Windows Application", WS_OVERLAPPED);
```

As you will see shortly, various styles can be applied to the same window. To combine styles, you use the bitwise OR operator represented by the symbol |. For example, if you have a style called WS_ONE and you want to combine it with the WS_OTHER style, you can use WS_ONE | WS_OTHER.

The title bar serves various purposes. For example, it displays the name of the window. In this case the window is called Window Application. The title bar also allows the user to move a window. To do this, the user would click and drag a section of the title bar while moving in the desired direction.

After using a window, the user may want to close it. This is made possible by using or adding the WS_SYSMENU style. This style adds a button with X that is called the System Close button X. Here is an example:

```
Create(NULL, "Windows Application", WS_VISIBLE | WS_SYSMENU);
```

![](img/8d750926e7c1e0d6ded8725292a4384d_48_1.png)

Figure 26: A Frame with System Menu

When a window displays, it occupies a certain area of the screen. To access other windows, for example to reveal a window hidden behind, the user can shrink the size of the window completely and make it disappear from the screen without closing the window. This is referred to as minimizing the window. The ability to minimize a window is made possible with the presence of a system button called Minimize button. To allow this, you provide or add the WS_MINIMIZEBOX style:

```
Create(NULL, "Windows Application", WS_VISIBLE | WS_SYSMENU | WS_MINIMIZEBOX);
```

![](img/8d750926e7c1e0d6ded8725292a4384d_49_0.png)

Figure 27: A Frame with a Minimize Button

As opposed to minimizing the window, the user can change its size to use the whole area of the screen. This is referred to as maximizing the window. This feature is provided through the system Maximize button. To allow this functionality, provide or add the WS_MAXIMIZEBOX style.

If you create a window with the WS_SYSMENU and the WS_MINIMIZEBOX style but not the WS_MAXIMIZEBOX style, the Maximize button would be disabled and the user would not be able to maximize the window:

```
Create(NULL, "Windows Application", WS_VISIBLE | WS_SYSMENU | WS_MINIMIZEBOX);
```

![](img/8d750926e7c1e0d6ded8725292a4384d_49_1.png)

Figure 28: A Frame with a Maximize Button

On the other hand, if you do not want the user to be able to minimize the window, create a window with the WS_SYSMENU and the WS_MINIMIZEBOX without the WS_MAXIMIZEBOX styles:

```
Create(NULL, "Windows Application", WS_VISIBLE | WS_SYSMENU | WS_MAXIMIZEBOX);
```

Therefore, if you want to provide all three system buttons, provide their styles.

You can also control whether the window appears minimized or maximized when it comes up. To minimize the window at startup, apply the WS_MINIMIZE style. On the other hand, to have a maximized window when it launches, use the WS_MAXIMIZE style. This style also provides a window with borders. If you had not specified the WS_CAPTION, you can make sure that a window has borders using the WS_BORDER value.

One of the effects the user may want to control on a window is its size. For example, the user may want to narrow, enlarge, shrink, or heighten a window. To do this, the user would position the mouse on one of the borders, click and drag in the desired direction. This action is referred to as resizing a window. For the user to be able to change the size of a window, the window must have a special type of border referred to as a thick frame. To provide this border, apply or add the WS_THICKFRAME style:

```
Create(NULL, "Windows Application",
           WS_VISIBLE | WS_SYSMENU | WS_MINIMIZEBOX |
           WS_MAXIMIZEBOX | WS_THICKFRAME);
```

Because many windows will need this functionality, a special style can combine them and it is called WS_OVERLAPPEDWINDOW. Therefore, you can create a resizable window as follows:

```
Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW);
```

### Practical Learning: Building a Regular Window

- 1. To create a resizable window, change the file as follows:

```
CSimpleFrame::CSimpleFrame()
{
   // Create the window's frame
   Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW);
}
```

- 2. Test the program. When the window comes up, minimize, maximize, restore, and resize it:

![](img/8d750926e7c1e0d6ded8725292a4384d_50_0.png)

Figure 29: Windows Application - Resizing

- 3. To close the window, click its system Close button

## 2.2.5 Windows Location

To locate things that display on the monitor screen, the computer uses a coordinate system similar to the Cartesian but the origin is located on the top left corner of the
