
```
WNDPROC lpfnWndProc;
int cbClsExtra;
int cbWndExtra;
HINSTANCE hInstance;
HICON hIcon;
HCURSOR hCursor;
HBRUSH hbrBackground;
LPCTSTR lpszMenuName;
LPCTSTR lpszClassName;
WNDCLASS, *PWNDCLASS;
```

If you are creating an MFC application, you can declare a **WNDCLASS** variable in your frame constructor. Here is an example:

```
#include <afxwin.h>

// The application class
class CExerciseApp : public CWinApp
{
    public:
        // Used to instantiate the application
        BOOL InitInstance();
};

// The class that displays the application's window
// and gives it "physical" presence (Real Estate)
class CMainFrame : public CFrameWnd
{
    public:
        // The window class will be created in this constructor
        CMainFrame();
};

CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
}

BOOL CExerciseApp::InitInstance()
{
    // Initialize the main window object
    m_pMainWnd = new CMainFrame();

    // Hoping everything is fine, return TRUE
    return TRUE;
}

// The global application object
CExerciseApp theApp;
```

Upon declaring a **WNDCLASS** variable, the compiler allocates an amount of memory space for it, as it does for all other variables. If you think you will need more memory than allocated, assign the number of extra bytes to the cbClsExtra member variable. Otherwise, the compiler initializes this variable to 0. If you do not need extra memory for your **WNDCLASS** variable, initialize this member with 0. If you are creating an MFC application, you can omit initializing the cbClsExtra member variable. Otherwise, you can do it as follows:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.cbClsExtra = 0;
}
```

Creating an application, as we saw earlier, is equivalent to creating an instance for it. To communicate to the WinMain() function that you want to create an instance for your application, which is, to make it available as a resource, assign the WinMain()'s hInstance argument to your WNDCLASS variable. We saw earlier that, to get an instance for your application, you can call the AfxGetInstanceHandle(). You can use the return value of this function to initialize the hInstance member variable of your WNDCLASS object:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.cbClsExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
}
```

If you omit doing this, the framework would initialize it with the main instance of the application. For this reason, you do not have to initialize the WNDCLASS::hInstance variable.

When an application has been launched and is displaying on the screen, which means an instance of the application has been created, the operating system allocates an amount of memory space for that application to use. If you think that your application's instance would need more memory than that, you can request that extra memory bytes be allocated to it. Otherwise, you can let the operating system handle this instance memory issue and initialize the cbWndExtra member variable to 0. For an MFC application, if you want to specify the amount of extra memory your application's instance would need, assign the desired number the same way:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
}
```

The style member variable specifies the primary operations applied on the window class. The actual available styles are constant values. For example, if a user moves a window or changes its size, you would need the window to be redrawn to get its previous characteristics. To redraw the window horizontally, you would apply the CS_HREDRAW. In the same way, to redraw the window vertically, you can apply the CS_VREDRAW.

The styles are combined using the bitwise operator OR (|). The CS_HREDRAW and the CS_VREDRAW styles can be combined and assigned to the style member variable as follows:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.style = CS_VREDRAW | CS_HREDRAW;
    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
}
```

On a regular basis, while the application is running, its controls will receive instructions from the user. This happens when the user clicks a mouse button or presses a keyboard keys. These actions produce messages that must be sent to the operating system to do something. Since there can be various messages for different reasons at any time, the messages are processed in a global function pointer called a window procedure. To define this behavior, you can create a pointer to function, also called a callback function. In this case, the function must return a 32-bit value specially intended for window procedures. It is called LRESULT. The name of the function is not important but it must carry some required pieces of information that make a message relevant and complete. For a Win32 application, the message must provide the following four pieces of information:

- The control that sent the message: Every object you will need in your program, just like everything in the computer, must have a name. The operating system needs this name to identify every object, for any reason. An object on Microsoft Windows is identified as a Handle. For Win32 controls, the handle is called HWND
- The type of message: The object that sends a message must let the operating system know what message it is sending. As we saw in Lesson 4 on Messages, there are various types of messages for different circumstances. Nevertheless, to make matters a little easier, we saw that each message is a constant positive natural number (unsigned int) identified with a particular name. The message identifier is passed as UINT
- Accompanying items: Because there are so many types of messages, you must provide two additional pieces of information to help process the message. These two items depend on the type of message and could be different from one type of message to another. The first accompanying item is a 32-bit type (unsigned int) identified as WPARAM. The second accompanying item is a 32-bit type of value (long) identified as LPARAM. Remember that these two can be different things for different messages. For a Win32 application, the messages can be carried in a function defined as follows:

```
LRESULT CALLBACK WindowProcedure(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam);
```

For a Win32 application, the hWnd argument is required because it specifies what Windows control sent the message. On an MFC application, the class that manages the controls knows what control sent the message, which means that you do not have to specify the window handle. Therefore, the window procedure would be declared as follows, omitting the HWND object because it is specified by the window that is sending the message:

```
virtual LRESULT WindowProcedure(UINT message, WPARAM wParam, LPARAM lParam);
```

To process the messages, and because there can be so many of them, the window procedure typically uses a switch control to list all necessary messages and process each one in turn (some of the messages are those we reviewed in Lesson 4). After processing a message, its case must return a value indicating whether the message was successfully processed or not and how the message was processed.

Regardless of the number of messages you process, there will still be messages that you did not deal with. It could be because they were not sent even though they are part of the Windows control(s) used in your application. If you did not process some messages, you should/must let the operating system take over and process it. This is done because the operating system is aware of all messages and it has a default behavior or processing for each one of them. Therefore, you should/must return a value for this to happen. The value returned is typically placed in the default section of the switch condition and must simply be a DefWindowProc() function. For a Win32 application, its syntax is:

```
LRESULT DefWindowProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam);
```

For an MFC application, the syntax used for this function is:

```
virtual LRESULT DefWindowProc(UINT message, WPARAM wParam, LPARAM lParam);
```

This function is returned to Windows, saying "There are messages I couldn't process. Do what you want with them". The operating system would simply apply a default processing to them. The values returned by the DefWindowProc() function should be the same passed to the procedure.

The most basic message you can process is to make sure a user can close a window after using it. This can be done with a function called PostQuitMessage(). Its syntax is:

```
VOID PostQuitMessage(int nExitCode);
```

This function takes one argument which is the value of the LPARAM argument. To close a window, you can pass the argument as WM_QUIT.

The name of the window procedure must be assigned to the lpfnWndProc member variable of the WNDCLASS variable.

Because we are using MFC to visually build our applications, you usually will not need to define a window procedure to process Windows messages, unless the control you are using is lacking a message that you find relevant. The Windows controls we will use in this book have messages and notifications that apply the most regular behaviors they need to offer. If you do not process all messages of a control, which will happen most of the time, their default behavior are part of the AfxWndProc procedure. Therefore, you can simply assign it to the lpfnWndProc member variable of your WNDCLASS variable:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.style         = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc   = AfxWndProc;
    WndCls.cbClsExtra    = 0;
    WndCls.cbWndExtra    = 0;
}
```
