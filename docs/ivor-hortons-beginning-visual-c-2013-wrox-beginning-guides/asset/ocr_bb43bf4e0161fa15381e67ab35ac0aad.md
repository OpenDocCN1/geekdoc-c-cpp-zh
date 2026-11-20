You need to derive your own application class from CWinApp to produce your application type. You will define a specialized version of the class to suit your application needs. The code for this is as follows:

```
```cpp
class COurApp: public CWinApp
{
public:
    virtual BOOL InitInstance() override;
};
```
```

As you might expect for a simple example, there isn’t a great deal of specialization necessary. You’ve only included one member in the definition of the class: the `InitInstance()` function. This function is defined as a virtual function in the base class, so it’s an override in your derived class; you are simply redefining the base class function for your application class. All the other data and function members that you need in the class are inherited from CWinApp.

The application class is endowed with quite a number of data members, many of which correspond to variables that are used as arguments in Windows API function calls. For example, the `m_pszAppName` member stores a pointer to a string that defines the name of the application. The `m_nCmdShow` member specifies how the application window is to be shown when the application starts up. You don’t need to go into all the inherited data members now. You’ll see how they are used as the need arises in developing application-specific code.

In deriving your own application class from CWinApp, you must implement `InitInstance()`. Your version will be called by the version of `WinMain()` that is provided by the MFC, and you’ll include code in the function to create and display your application window. However, before you write `InitInstance()`, I should introduce you to an MFC class that defines a window.

# The Window Class

Your MFC application needs a window to provide the interface to the user; this is referred to as a _frame window_. You derive a window class for the application from the MFC class `CFrameWnd`, which is designed specifically for this purpose. Because `CFrameWnd` provides everything for creating and managing an application window, all you need to add to the derived class is a constructor. This will enable you to specify the title bar text for the window to suit the application context:

```
```cpp
class COurWnd: public CFrameWnd
{
public:
    // Constructor
    COurWnd()
    {
        Create(NULL, _T("Our Dumb MFC Application"));
    }
};
```
```

The `Create()` function that you call in the constructor is inherited from the base class. It creates the window and attaches it to the `COurWnd` object that is being created. Note that the `COurWnd` object is not the same thing as the window that is displayed by Windows — the class object and the physical window are distinct entities.