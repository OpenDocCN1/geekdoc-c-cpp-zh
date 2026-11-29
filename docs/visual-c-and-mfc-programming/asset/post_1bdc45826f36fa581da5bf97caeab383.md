
AssertValid(): This method is used to check your class. Because an inherited class is usually meant to provide new functionality based on the parent class, when you create a class based on CObject, you should provide a checking process of your variables. In this case you should provide your own implementation of the AssertValid() method. You can use it for example to check that an unsigned int variable is always positive.

The objects of an applications send messages to the operating system to specify what they want. The MFC provides a special class to manage these many messages. The class is called CCmdTarget. We will come back to it when dealing with messages.

## 2.1.3 The Basic Application

To create a program, also called an application, you derive a class from the MFC's CWinApp. CWinApp stands for Class For A Windows Application.

Here is an example of deriving a class from CWinApp:

```
struct CSimpleApp : public CWinApp
{
};
```

Because the CWinApp class is defined in the AFXWIN.H header file, make sure you include that file where CWinApp is being used. To make your application class available and accessible to the objects of your application, you must declare a global variable from it and there must be only one variable of your application:

```
struct CSimpleApp : public CWinApp
{
};
CSimpleApp theApp;
```

The CWinApp class is derived from the CWinThread class. The CWinApp class provides all the basic functionality that an application needs. It is equipped with a method called InitInstance(). To create an application, you must override this method in your own class. Its syntax is:

```
virtual BOOL InitInstance();
```

This method is used to create an application. If it succeeds, it returns TRUE or a non-zero value. If the application could not be created, it returns FALSE or 0. Here is an example of implementing it:

```
struct CSimpleApp : public CWinApp
{
    BOOL InitInstance() { return TRUE; }
};
```

Based on your knowledge of C++, keep in mind that the method could also have been implemented as:

```
struct CSimpleApp : public CWinApp
{
    BOOL InitInstance()
    {
} return TRUE;
};
```

or:

```
struct CSimpleApp : public CWinApp
{
    BOOL InitInstance();
};

BOOL CSimpleApp::InitInstance()
{
    return TRUE;
}
```

## Practical Learning: Building a Simple Application

- 1. Start Microsoft Visual Studio or Microsoft Visual C++
- 2. On the main menu, click File -> New...
- 3. In the Project tab, click Win32 Application
   Specify the Name to Windows Fundamentals

![](img/8d750926e7c1e0d6ded8725292a4384d_39_0.png)

Figure 16: New Project - Windows Fundamentals

- 4. Click OK

- 5. In the Win32 Application – Step 1 of 1, click the An Empty Project radio button

![](img/8d750926e7c1e0d6ded8725292a4384d_40_0.png)

Figure 17: Win32 Application Wizard - Windows Fundamentals

- 6. Click Finish and click OK

- 7. To make sure that this application uses MFC, on the main menu, click Project -> Settings...

- 8. In Project Settings dialog box, in the General tab, in the Microsoft Foundation Classes combo box, select Use MFC In A Shared DLL Use MFC in a Shared DLL.

![](img/8d750926e7c1e0d6ded8725292a4384d_40_1.png)

Figure 18: Window Frame Property Pages

- 9. Click OK

- 10. Create a C++ Source File and Name it Exercise

![](img/8d750926e7c1e0d6ded8725292a4384d_41_0.png)

Figure 19: Add New Item - Windows Fundamentals

- 11. Click Open

- 12. To create the application, change the file as follows:

```
#include <afxwin.h>

struct CSimpleApp : public CWinApp
{
    BOOL InitInstance() { return TRUE; }
};

CSimpleApp theApp;
```

- 13. To test the application, press Ctrl + F5

![](img/8d750926e7c1e0d6ded8725292a4384d_41_1.png)

Figure 20: Microsoft Development Environment - Message Box

- 14. When asked whether you would like to build the project, click Yes

- 15. Nothing will appear because we did not define an expected behavior

## 2.2 Frames Fundamentals

## 2.2.1 Introduction

The basic functionality of a window is defined in a class called **CWnd**. An object created from **CWnd** must have a parent. In other words, it must be a secondary window, which is a window called from another, existing window.

The **CWnd** class gives birth to a class called **CFrameWnd**. This class actually describes a window or defines what a window looks like. The description of a window includes items such as its name, size, location, etc. To create a window using the **CFrameWnd** class, you must create a class derived from the **CFrameWnd** class.

![](img/8d750926e7c1e0d6ded8725292a4384d_42_0.png)

Figure 21: Window Illustration

As in real world, a Microsoft Windows window can be identified on the monitor screen because it has a frame. To create such a window, you can use the **CFrameWnd** class. **CFrameWnd** provides various alternatives to create a window. For example, it is equipped with a method called Create(). The Create() method uses a set of arguments that define a complete window.

The syntax of the **CFrameWnd::Create()** method is as follows:

```
BOOL Create(
    LPCTSTR lpszClassName,
    LPCTSTR lpszWindowName,
    DWORD dwStyle = WS_OVERLAPPEDWINDOW,
    const RECT& rect = rectDefault,
    CWnd* pParentWnd = NULL,
    LPCTSTR lpszMenuName = NULL,
    DWORD dwExStyle = 0,
    CCreateContext* pContext = NULL );
```

As you can see, only two arguments are necessary to create a window, the others, though valuable, are optional.

As you should have learned from C++, every class in a program has a name. The name lets the compiler know the kind of object to create. The name of a class follows the conventions used for C++ names. That is, it must be a null-terminated string. Many classes used in Win32 and MFC applications are already known to the Visual C++ compiler. If the compiler knows the class you are trying to use, you can specify the lpszClassName as **NULL**. In this case, the compiler would use the characteristic of the **CFrameWnd** object as the class' name. Therefore, the Create() member function can be implemented as follows:

```
Create(NULL);
```

Every object in a computer has a name. In the same way, a window must have a name. The name of a window is specified as the lpszWindowName argument of the Create() method. In computer applications, the name of a window is the one that displays on the top section of the window. This is the name used to identify a window or an application. For example, if a window displays Basic Windows Application, then the object is called the "Basic Windows Application Window". Here is an example:

```
Create(NULL, "Basic Windows Application");
```

![](img/8d750926e7c1e0d6ded8725292a4384d_43_0.png)

Figure 22: A Window Frame with Title Bar

In all of your windows, you should specify a window name. If you omit it, the users of your window would have difficulty identifying it. Here is an example of such a window:

![](img/8d750926e7c1e0d6ded8725292a4384d_43_1.png)

Figure 23: A Window Frame with no Caption

## 2.2.2 Reference to the Main Window

After creating a window, to let the application use it, you can use a pointer to the class used to create the window. In this case, that would be (a pointer to) CFrameWnd. To use the frame window, assign its pointer to the CWinThread::m_pMainWnd member variable. This is done in the InitInstance() implementation of your application.

At any time, to get a pointer to m_pMainWnd anywhere in your program, you can call the AfxGetMainWnd() function. Its syntax is:

```
CWnd* AfxGetMainWnd();
```

This function simply returns a pointer to CWnd. Because all MFC's window objects are based on the CWnd class, this function can give you access to the main class used for the application.

### Practical Learning: Creating a Simple Window

- 1. To create a frame for the window, in the file, type the following:

```
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
    public:
        CSimpleFrame()
        {
            // Create the window's frame
            Create(NULL, "Windows Application");
        }
};

struct CSimpleApp : public CWinApp
{
    BOOL InitInstance()
    {
        // Use a pointer to the window's frame for the application
        // to use the window
        CSimpleFrame *Tester = new CSimpleFrame ();
        m_pMainWnd = Tester;

        // Show the window
        m_pMainWnd->ShowWindow(SW_SHOW);
        m_pMainWnd->UpdateWindow();

        return TRUE;
    }
};
```

```
CSimpleApp theApp;
```

- 2. Save the file.
- 3. To implement the methods outside of their classes, change the file as follows:

```
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
    public:
        CSimpleFrame();
};

CSimpleFrame::CSimpleFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application");
}

struct CSimpleApp : public CWinApp
{
    BOOL InitInstance();
};

BOOL CSimpleApp::InitInstance()
{
