```
SetBkMode(hDC, TRANSPARENT); // Set text background mode

// Now draw the text in the window client area
DrawText(
    hDC, // Device context handle
    "T"But, soft! What light through yonder window breaks)", // Indicate null terminated string
    -1, // Rectangle in which text is to be drawn
    &Rect, // Text format - single line
    DT_SINGLELINE | // centered in the line
    DT_CENTER | // line centered in &Rect
    DT_VCENTER); //
EndPaint(hWnd, &sPaintSt); // Terminate window redraw operation
return 0;

case WM_DESTROY: // Window is being destroyed
    PostQuitMessage(0);
    return 0;
}
return DefWindowProc(hWnd, message, wParam, lParam);
}
```

# How It Works

Apart from the last statement, the entire function body is just a switch statement. A particular case is selected based on the message ID that is passed to the function through the message parameter. Because this example is simple, you need to process only two types of message: WM_PAINT and WM_DESTROY. You hand all other messages back to Windows by calling the defWindowProc() function after the switch statement. The arguments to defWindowProc() are those that were passed to the function, so you are just passing them back as they are. Note the return statement at the end of processing each message type. For the messages that you handle, a zero value is returned.

# TRY IT OUT A Simple Windows API Program

Because you have written WinMain() and WindowProc() to handle messages, you have enough to create a complete Windows program using just the Windows API. Of course, you'll need to create a project for this program, but instead of choosing Win32 Console Application as you've done up to now, you should create this project using the Win32 Project template. You should elect to create it as an empty project with the name Ex11_01 and add the Ex11_01.cpp file that will contain the following code:

```
// Ex11_01.cpp Native windows program to display text in a window
// Include windows.h
#include <tchar.h>
LRESULT CALLBACK WindowProc(HWND hWnd, UINT message,
WPARAM wParam, LPARAM lParam);
// Insert code for WinMain() here (Listing OFWIN_1)
// Insert code for WindowProc() here (Listing OFWIN_2)
```