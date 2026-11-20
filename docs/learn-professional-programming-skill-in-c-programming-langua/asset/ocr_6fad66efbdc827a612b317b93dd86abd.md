# Program # 3

Write a Win32 Application program using the Visual C++ .NET that displays a Message Box in a Window and handles the return values or IDs of the Message Box buttons. For example, create the YES and NO buttons on the message box and handle their codes when we press the YES or NO buttons.

# Program

```
#include <windows.h>

//Declare the Window Class constant String
LPCTSTR WindowClassName = L"MyWin32Application";
//Declare the Window Name or Title
LPCTSTR WindowName = L"A Win32 Application Window";

//Declare the Prototype of the Window Procedure Function
LRESULT CALLBACK WindowProcedure(HWND hWindow,
                                 UINT Msg,
                                 WPARAM wParam,
                                 LPARAM lParam);

//The Main or Driver function of the program
INT CALLBACK WinMain(HINSTANCE hInstance,
                     HINSTANCE hPrevInstance,
                     LPSTR lpCmdLine,
                     int nCmdShow)
{
//Declare a variable from the MSG Structure
MSG Msg;
//Declare an Handle for the Window
HWND hWindow;
//Declare a variable from the WNDCLASSEX Class Structure
WNDCLASSEX WindowClassEx;

//Initialize the members or attributes of the WNDCLASSEX
//Class Structure
WindowClassEx.cbSize = sizeof(WNDCLASSEX);
WindowClassEx.style = CS_HREDRAW | CS_VREDRAW;
```