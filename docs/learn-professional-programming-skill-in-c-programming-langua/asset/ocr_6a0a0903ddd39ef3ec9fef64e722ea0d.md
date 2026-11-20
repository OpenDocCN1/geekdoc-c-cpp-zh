```
WS_OVERLAPPEDWINDOW,
CW_USEDEFAULT,
CW_USEDEFAULT,
CW_USEDEFAULT,
CW_USEDEFAULT,
NULL, NULL, hInstance, NULL);

//Check the Handle of the window if the Window is not created
//then terminate the program
if (hWindow == NULL)
return 0;

//Display the normal window on the Screen
ShowWindow(hWindow, SW_SHOWNORMAL);
UpdateWindow(hWindow);

//Handle and translate the Window Messages
while( GetMessage(&Msg, NULL, 0, 0) )
{
TranslateMessage(&Msg);
DispatchMessage(&Msg);
}

//The Main body of the Window Procedure
LRESULT CALLBACK WindowProcedure(HWND hWindow,
UINT Msg,
WPARAM wParam,
LPARAM lParam)
{
switch(Msg)
{
case WM_DESTROY:
PostQuitMessage(WM_QUIT);
break;
default:
return DefWindowProc(hWindow, Msg, wParam, lParam);
}
return 0;
}
```