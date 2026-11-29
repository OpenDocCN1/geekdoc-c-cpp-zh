# ## 2.3.2 Message Box Creation

To create a message box, the Win32 library provides a global function called MessageBox. Its syntax is:

```
int MessageBox(HWND hWnd, LPCTSTR lpText, LPCTSTR lpCaption, UINT uType);
```

If you want to use this version from Win32, because it is defined outside of MFC, you should start it with the scope access operator "::" as follows:

```
::MessageBox(...);
```

As we will see shortly, the Win32's MessageBox() function requires a handle (not necessarily difficult to provide but still...), to make the creation of a message a little easier, the CWnd class provides its own version of the MessageBox() function. Its syntax is:

```
int MessageBox(LPCTSTR lpszText, LPCTSTR lpszCaption = NULL, UINT nType = MB_OK);
```

To still make it easier, Visual C++ (actually a concept called the Framework) provides a function called AfxMessageBox also used to create a message box. Although this function also is global, its scope is limited to MFC applications (this means that you can use the Win32's global MessageBox() function with any compiler used on the Microsoft Windows operating systems but you cannot use the MFC's global AfxMessageBox() function with any compiler other Visual C++). The syntaxes of the AfxMessageBox() function are:

```
int AfxMessageBox(LPCTSTR lpszText, UINT nType = MB_OK, UINT nIDHelp = 0); int AFXAPI AfxMessageBox(UINT nIDPrompt, UINT nType = MB_OK, UINT nIDHelp = (UINT) -1);
```

Based on the above functions, a message box can be illustrated as follows:

![](bbox=[0.26, 0.56, 0.83, 0.71])

Figure 36: Components of a Message Box

# ## 2.3.3 Message Box Implementation

As seen above, you have the choice among three functions to create a message. There is no valid reason that makes one of them better than the other. They do exactly the same thing. The choice will be based on your experience and factors beyond our understanding.

If you decide to use the Win32's MessageBox() function, you must specify the handle to the application that created the message box. As we will learn eventually when we study