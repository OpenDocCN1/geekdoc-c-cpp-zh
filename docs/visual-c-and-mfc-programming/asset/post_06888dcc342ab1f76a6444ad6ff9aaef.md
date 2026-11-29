
This method gives focus to the control that called it. In the following example, an edit box identified as IDC_EDIT1 will receive focus when the user clicks the button:

```
void CFormView1View::OnButton2()
{
    // TODO: Add your control notification handler code here
    CButton *btnFirst;

    btnFirst = (CButton *)GetDlgItem(IDC_EDIT1);
    btnFirst->SetFocus();
}
```

Once a control receives focus, it initiates a **WM_SETFOCUS** message, which fires an **OnSetFocus()** event. The syntax of the **CWnd::OnSetFocus()** event is:

```
afx_msg void OnSetFocus(CWnd* pOldWnd);
```

You can use this event to take action when, or just before, the control receives focus. In the following example, when an edit box receives focus, a message box is displayed:

```
void CFormView1View::OnSetFocusEdit3()
{
    // TODO: Add your control notification handler code here
    MessageBox("The Result edit box should not receive focus!!!");
}
```

At anytime, to find out what control has focus, call the **CWnd::GetFocus()** method. Its syntax is:

```
static CWnd* GetFocus();
```

This method returns a handle to the control that has focus at the time the method is called. While the user is interacting with your application, the focus changes constantly. For this reason, you should avoid using the return type of this method from various events or member functions. In other words, do not globally declare a CWnd variable or pointer, find out what control has focus in an event Event1 and use the returned value in another event Event2 because, by the time you get to Event2, the control that had focus in Event1 may have lost focus. In fact, the dialog box that holds the control or the main application may have lost focus. Therefore, use the **GetFocus()** method only locally.

### 14.2.9 The Window's Visibility

After a window or a control has been created, for the user to take advantage of it, it must be made visible. As we will learn in other lessons, when it comes to their visibility, there are two types of windows: those the user can see and interact with, and those invisible controls that work only behind the scenes and cannot be displayed to the user.

During control design and when we reviewed their styles, we saw that a window can be made displayed to the user by setting its **Visible** property to True or by adding it the **WS_VISIBLE** style.

If you did not set the **Visible** property to True or did not add the **WS_VISIBLE** style, the control would be hidden (but possibly available). Therefore, if at any time a window is hidden, you can display it by calling the **CWnd::ShowWindow()** method. Its syntax is:

```
BOOL ShowWindow(int nCmdShow);
```

This method is used to display or hide any window that is a descendant of **CWnd**. Its argument, *nCmdShow*, specifies what to do with the appearance or disappearance of the object. Its possible values are:

| Value | Description |
| :--- | :--- |
| SW_SHOW | Displays a window and makes it visible |
| SW_SHOWNORMAL | Displays the window in its regular size. In most circumstances, the operating system keeps track of the last location and size a window such as Internet Explorer or My Computer had the last time it was displaying. This value allows the OS to restore it |
| SW_SHOWMINIMIZED | Opens the window in its minimized state, representing it as a button on the taskbar |
| SW_SHOWMAXIMIZED | Opens the window in its maximized state |
| SW_SHOWMINNOACTIVE | Opens the window but displays only its icon. It does not make it active |
| SW_SHOWNA | As previous |
| SW_SHOWNOACTIVATE | Retrieves the window's previous size and location and displays it accordingly |
| SW_HIDE | Used to hide a window |
| SW_MINIMIZE | shrinks the window and reduces it to a button on the taskbar |
| SW_RESTORE | If the window was minimized or maximized, it would be restored to its previous location and size |

To use one of these constants, pass it to the **ShowWindow()** method. For example, to minimize a window that is minimizable, you would use code as follows:

```
ShowWindow(SW_SHOWMINIMIZED);
```

Remember that this method is used to either hide or to display a control by passing the appropriate constant, **SW_HIDE** to hide and **SW_SHOW** to display it. Here is an example that displays a control that missed the **WS_VISIBLE** property when it was created:

```
void CSecondDlg::OnFirstControl()
{
    // TODO: Add your control notification handler code here
    CWnd *First = new CWnd;
    CString StrClsName = AfxRegisterWndClass(CS_VREDRAW | CS_HREDRAW,
                                            LoadCursor(NULL, IDC_CROSS),
                                            (HBRUSH)GetStockObject(BLACK_BRUSH),
                                            LoadIcon(NULL, IDI_WARNING));

    First->Create(StrClsName, NULL, WS_CHILD);
    First->ShowWindow(SW_SHOW);
}
```

When the **ShowWindow()** method is called with the **SW_SHOW** value, if the control was hidden, it would become visible; if the control was already visible, nothing would happen. In the same way, when this method is called with the SW_HIDE argument, the control would be hidden, whether it was already hidden or not.

If you want to check the visibility of a control before calling the ShowWindow() method, you can call the CWnd::IsWindowVisible() method. Its syntax is:

```
BOOL IsWindowVisible() const;
```

This method returns TRUE if the control that called it is already visible. If the control is hidden, the method returns FALSE.

### 14.2.10 The Window's Availability

We saw that when a control has been created, it is available to the user who can interact with its value. This is because a control usually has its Disable property to False or unchecked. A control is referred to as disabled if the user can see it but cannot change its value.

If for any reason a control is disabled, to enable it, you can call the CWnd::EnableWindow() method. In fact, the EnableWindow() method is used either to enable or to disable a window. Its syntax is:

```
BOOL EnableWindow(BOOL bEnable = TRUE);
```

Here is an example that disables a control called Memo:

```
void CSecondDlg::OnDisableMemo()
{
    // TODO: Add your control notification handler code here
    // Memo->EnableWindow(FALSE);
}
```

When calling the EnableWindow() method, if you pass the FALSE value, the control is disabled, whether it was already disabled or not. If you pass the TRUE constant, it gets enabled even it was already enabled. Sometimes you may want to check first whether the control is already enabled or disabled. This can be accomplished by calling the CWnd::IsWindowEnabled(). Its syntax is:

```
BOOL IsWindowEnabled() const;
```

This method checks the control that called it. If the control is enabled, the member function returns TRUE. If the control is disabled, this method returns FALSE. Here is an example:

```
void CSecondDlg::OnDisableMemo()
{
    // TODO: Add your control notification handler code here
    if ( Memo->IsWindowEnabled() == TRUE )
        Memo->EnableWindow(FALSE);
    else if ( Memo->IsWindowEnabled() )
        Memo->EnableWindow();
}
```

Here is a simplified version of the above code:

```
void CSecondDlg::OnDisableMemo()
{
 // TODO: Add your control notification handler code here
 Memo->EnableWindow((Memo->IsWindowEnabled()));
}
```

## 14.3 Access to a Controls Instance and Handle

### 14.3.1 The Instance of an Application

When you create a Win32 application using the WinMain() function, or if you create an MFC application using the CWinApp class, when the application comes up, it creates an instance, which is usually the hInstance argument of the WinMain() function. In the same way, when you create an MFC application, which is done using a class based on CWinApp, and when the application comes up, it creates an instance. Sometimes you will need to refer to the instance of your application. We have already mentioned that you can do this by calling the CWinApp::m_hInstance member variable. Alternatively, for an MFC application, you can call the AfxGetInstanceHandle() global function to get a handle to the instance of your application. This could be accessed as follows:

```
BOOL CDialog1Dlg::OnInitDialog()
{
 CDialog::OnInitDialog();
 // Set the icon for this dialog. The framework does this automatically
 // when the application's main window is not a dialog
 SetIcon(m_hIcon, TRUE); // Set big icon
 SetIcon(m_hIcon, FALSE); // Set small icon
 // TODO: Add extra initialization here
 HINSTANCE InstanceOfThisApp = AfxGetInstanceHandle();
 return TRUE; // return TRUE unless you set the focus to a control
}
```

### 14.3.2 The Handle to a Window

We saw with Win32 applications that, when creating a parent window, if you want to refer to that parent control, you should use the value returned by the CreateWindow() or the CreateWindowEx() function, which is an HWND value. If you are creating an MFC application, you usually call the Create() method of the window you are creating. As the parent of all window classes of an MFC application, CWnd provides a member variable called m_hWnd. It is defined as follows:

```
HWND m_hWnd;
```

This public variable is inherited by all classes that are based on CWnd, which includes all MFC window objects. Consequently, m_hWnd gives you access to the handle to the window you have created. For example, the CDialog class, which is based on CWnd but is the most used host of Windows controls, can provide its m_hWnd variable as the parent of its control. Here is an example:
