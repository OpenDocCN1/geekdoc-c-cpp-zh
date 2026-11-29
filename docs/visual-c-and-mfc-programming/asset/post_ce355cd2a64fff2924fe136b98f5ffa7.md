
If you do not want to show a cursor, you can use the Win32 API ShowCursor() function. Its syntax is:

```
int ShowCursor(BOOL bShow);
```

To hide a cursor, specify the argument as FALSE.

## Practical Learning: Creating a Cursor

- 1. To create a new cursor, on the main menu, click Project -> Add Resource
- 2. In the Insert Resource or Add Resource dialog box, click Cursor and click New
- 3. In the Resource View, right-click the name of the cursor and click Properties
- 4. Change its ID to IDC_APP_CURS and its filename to appcurs.cur
- 5. On the Toolbox, click the Line tool and select the black color
- 6. Design the cursor as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_90_0.png)

- 7. To define the hot spot, on the toolbar of the editor, click the Set Hot Spot button

![](img/8d750926e7c1e0d6ded8725292a4384d_90_1.png)

Click the middle of the square:

![](img/8d750926e7c1e0d6ded8725292a4384d_90_2.png)

- 8. Save All
- 9. Close the Cursor Properties window.

## 3.8 The String Table

### 3.8.1 Description

A string table is a list of all object strings that are part of an application. It allows any part of the program to refer to that table when a common string is needed. The advantage of a string table is that it can be used as a central place where to store or retrieve strings that any other objects of the application may need. These can include the titles or captions of Windows controls, the formatting strings used inside of functions or controls.

### 3.8.2 Creating and Using a String Table

When you install Microsoft Visual C++, it also installs a lot of strings that are readily available for your applications. Most of the time, you will also need to create additional or your own strings. To create a string table, from the Add Resource dialog, click String Table and click New. Each item of the table is made of three sections: an identifier, a constant natural number, and a caption.

To add a new item, you can right-click in the String Table window and click New String. You can also double-click the last empty row in the window. You can also press Insert. Either case, the String Properties would display.

You can either type a new ID or select an existing ID from the ID combo box. Then type the associated string in the Caption box. Consequently, you would have created a String Table:

![](img/8d750926e7c1e0d6ded8725292a4384d_91_0.png)

The identifier, ID, is the same type of ID used when creating the resources earlier. In fact, most of the IDs used on a string table are shared among resources, as we will learn when reviewing the CFrameWnd::LoadFrame() method.

The value column contains a constant LONG integer for each identifier. You will not need to specify this number when using the String Table window; Visual C++ automatically and independently creates and manages those numbers. If you want to create a string and specify your own number, on the main menu of MSVC 6, you can click View -> Resource Symbols...

### Figure 48: Resource Symbols

In the Resource Symbols window, to create a new string, click the New... button to display the New Symbol dialog box:

![](img/8d750926e7c1e0d6ded8725292a4384d_92_1.png)

### Figure 49: New Symbol

You can then type an Identifier in the Name edit box and the desired number in the Value edit box. Overall, you should only use numbers between 101 and 127 and avoid numbers over 57344.

To edit an item from the String Table window, double-click the row needed to display the String Properties window with the selected item.

## 3.9 Other Techniques of Creating Windows

### 3.9.1 Window Registration and Standard Resources

The CFrameWnd::Create() method we have used so far provides a quick mechanism to create a window. Unfortunately, it is not equipped to recognize custom resources. In reality, this method is only used to create a window, not to receive resources. As we saw in its syntax, its first argument, lpszClassName is used to get a window that has been built, that is, a window whose resources have been specified. If you do not specify these resources, that is, if you pass the lpszClassName argument as NULL, the compiler would use internal default values for the window. These defaults are: a window that can be redrawn when the user moves or resizes it, a white background for the main area of the window, the arrow cursor, and the Windows' flat icon, called IDI_APPLICATION.

To use your own resources, you must first create then register them. To register the resources, you can call the AfxRegisterWndClass() global function. Its syntax is:

```
LPCTSTR AFXAPI AfxRegisterWndClass(UINT nClassStyle,
    HCURSOR hCursor = 0,
    HBRUSH hbrBackground = 0,
    HICON hIcon = 0);
```

As you can see, this function is used to register, the window style, a cursor, a color for the background, and an icon. After registering the window's style or the style and the resources, this function returns a (constant) string that can be passed as the first argument of the CFrameWnd::Create() method.

## Practical Learning: Using Standard Resources

- 1. To use the AfxRegisterWndClass() function with default values, change the Exercise.cpp file as follows:

```
class CResFrame : public CFrameWnd
{
    public:
        CResFrame()
        {
            const char *RWC = AfxRegisterWndClass(NULL, NULL,
                                                (HBRUSH)::GetStockObject(WHITE_BRUSH),
                                                NULL);
            Create(RWC, "Resources Fundamentals", WS_OVERLAPPEDWINDOW,
                   CRect(200, 120, 640, 400), NULL);
        }
};
```

- 2. Test the application
- 3. After viewing the window, close it and return to MSVC
- 4. To use a standard cursor and a standard icon, change the Exercise.cpp file as follows:

```
CResFrame()
{
    HCURSOR hCursor;
    HICON hIcon;

    hCursor = AfxGetApp()->LoadStandardCursor(IDC_SIZEALL);
    hIcon   = AfxGetApp()->LoadStandardIcon(IDI_EXCLAMATION);

    const char *RWC = AfxRegisterWndClass(CS_VREDRAW | CS_HREDRAW,
                                            hCursor,
                                            (HBRUSH)GetStockObject(BLACK_BRUSH),
                                            hIcon);
    Create(RWC, "Resources Fundamentals", WS_OVERLAPPEDWINDOW,
           CRect(200, 120, 640, 400), NULL);
}
```

- 5. Test the application

![](img/8d750926e7c1e0d6ded8725292a4384d_94_0.png)

- 6. After viewing the window, close it and return to MSVC

### 3.9.2 Window Registration and Custom Resources

If the standard cursors and/or icons are not enough, you can create your own. To create your own cursor, display and select Cursor from the Add Resource dialog box. A starting but empty cursor would be displayed. Design the cursor to your liking.

To use a custom cursor, you can retrieve its identifier and pass it to the **CWinApp::LoadCursor()** method. It is overloaded as follows:

```
HCURSOR LoadCursor(LPCTSTR lpszResourceName) const;
HCURSOR LoadCursor(UINT nIDResource) const;
```

To use a custom icon, you can pass its identifier to the **CWinApp::LoadIcon()** method overloaded as follows:

```
HICON LoadIcon(LPCTSTR lpszResourceName) const;
HICON LoadIcon(UINT nIDResource) const;
```

When calling one of these methods, you can simply pass its identifier as argument. You can also specify the resource identifier as a constant string. To do this, pass the name of the icon to the MAKEINTRESOURCE macro that would convert its identifier to a string.

## Practical Learning: Using Custom Resources

- 1. To use a custom cursor and a custom icon, change the Exercise.cpp file as follows:

```
#include <afxwin.h>
#include "resource.h"

class CResFrame : public CFrameWnd
{
public:
    CResFrame()
    {
        HCURSOR hCursor;
        HICON hIcon;

        hCursor = AfxGetApp()->LoadCursor(IDC_APP_CURSORS);
        hIcon = AfxGetApp()->LoadIcon(IDI_APP_ICO);

        const char *RWC = AfxRegisterWndClass(CS_VREDRAW | CS_HREDRAW,
                                              hCursor,
                                              (HBRUSH)GetStockObject(BLACK_BRUSH),
                                              hIcon);
        Create(RWC, "Custom Resources", WS_OVERLAPPEDWINDOW,
               CRect(200, 120, 640, 400), NULL);
    }
};

class CResApp : public CWinApp
{
public:
    BOOL InitInstance()
    {
        m_pMainWnd = new CResFrame;
        m_pMainWnd->ShowWindow(SW_SHOW);
        m_pMainWnd->UpdateWindow();

        return TRUE;
    }
};

CResApp theApp;
```

- 2. Test the application:
