BeginPaint() function retrieves the painting information of the windows and fills a structure PAINTSTRUCT with the retrieved information about the painting. This function is executed when a WM_PAINT message send to the window procedure. The WM_PAINT message sends automatically to the window procedure when an application window needs to update or repaint or when we send a request to update or repaint an application window. Following is its general declaration:

```
HDC BeginPaint(HWND hwnd, LPPAINTSTRUCT lpPaintStruct);
```

This function takes two parameters, hWindow, and lpPaintStruct. The first parameter hWindow is a handle to the current window we want to repaint. The second parameter lpPaintStruct is a long pointer to the structure PAINTSTRUCT that is used to receive the painting information of a specified window. When the BeginPaint() function is executed successfully then it returns a handle to the device context for the specified window otherwise, it returns NULL.

# # EndPaint Function

This function is used with the conjunction of BeginPaint() function to end or finish the painting process in a specified window that was started with the BeginPaint() function. Each BeginPaint() function must has an EndPaint() function to end or finish the painting process in a specified window. The BeginPaint() function is used before the painting process and the EndPaint() function is used after the painting process in a specified window. Following is its general declaration:

```
BOOL EndPaint(HWND hWindow, const PAINTSTRUCT *lpPaintStruct);
```

This function takes two parameters, hWindow, and *lpPaintStruct. The first parameter hWindow is a handle to the window we want to repaint. The second parameter *lpPaintStruct is a long pointer to the structure PAINTSTRUCT that contains information retrieved by the BeginPaint() function. This function returns a Boolean value