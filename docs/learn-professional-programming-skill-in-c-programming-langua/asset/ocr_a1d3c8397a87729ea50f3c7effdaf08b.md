either true or false. When this function is executed successfully then it returns true or non-zero value otherwise, it returns false or zero.

# The PAINTSTRUCT Structure

This structure contains information that is used to paint the client area of a window. When a specified window starts painting then the BeginPaint() function retrieves the painting information of the windows and fills the PAINTSTRUCT structure with the retrieved information about the painting. Following is its general declaration:

```
typedef struct PAINTSTRUCT
{
    HDC hdc;
    BOOL fBackgroundErase;
    RECT rcPaintRectangularArea;
    BOOL fRestore;
    BOOL fIncUpdate;
    BYTE rgbReservedMemory[16];
} PAINTSTRUCT;
```

This structure takes six attributes or members such as hDc, fBackgroundErase, rcPaintRectangularArea, fRestore, fIncUpdate, and rgbReservedMewmory[16].

# CreateDC() Function

This function is used to create a device context. Following is its general declaration:

```
HDC CreateDC(LPCTSTR lpszDisplayDevice,
               LPCTSTR lpszOutputDevice,
               LPCTSTR lpszOutput,
               const DEVMODE
               *lpInitializeData);
```

This function takes four parameters. These parameters are lpszDisplayDevice, lpszOutputDevice, lpszOutput, and *lpInitializeData. The first parameter lpszDisplayDevice is a long