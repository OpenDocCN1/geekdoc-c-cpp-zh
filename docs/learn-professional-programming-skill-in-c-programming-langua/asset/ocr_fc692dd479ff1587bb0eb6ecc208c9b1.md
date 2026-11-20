function is executed successfully then it returns a reference to the new created color for the specified device context as a COLORREF otherwise, this function returns NULL.

# GetDC() Function

This function is used to get a handle to the Device Context for the client area of a specified window. The Device Context is used in the GDI functions to draw graphics in the client area of a specified window. Following is the general declaration of the GetDC function:

```
HDC GetDC(HWND hWnd);
```

This function takes one parameter hWindow that indicates a handle to the window for which we want to get the Device Context. If we want to get a Device Context for the client area of a specified window then we give the handle of that specified window to the parameter of the GetDC() function. When this function is executed successfully then it returns a handle to the Device Context for the client area of a specified window otherwise, this function returns a NULL value.

# GetClientRect() Function

This function is used to get the coordinates of the client area of a specified window. This function gets the complete rectangular client area of a specified window that specifies the upper-left corner and the lower-right corner of the client area of a specified window. The client area of a window does not include the borders of the window. Following is the general declaration of the GetClientRect() function:

```
BOOL GetClientRect(HWND hWnd, LPRECT lpRectStructure);
```

This function takes two parameters such as hWindow and lpRectStructure. The first parameter hWindow is a handle to a specified window whose client coordinates are to be retrieved. The second parameter lpRectStructure is a long pointer to the RECT