Add the following prototype to Ex13_02C.cpp at the end of the existing function prototypes:

```
void UpdateStatusBarTime(HWND hWnd, double time);
```

Here's the function definition to add to the source file:

```
void UpdateStatusBarTime(HWND hWnd, double time)
{
    std::basic_stringstream <TCHAR> ss;    // Create a string stream
    ss.setf(std::ios::fixed, std::ios::floatfield);  // Turn on fixed & turn off float
    ss.precision(2);                        // Two decimal places
    ss << _T("") << time << _T(" seconds"); // Write time to ss
    SendMessage(GetDlgItem(hWnd, IDC_STATUS), SB_SETTEXT, 1, (LPARAM)(ss.str().c_str()));
}
```

The hard work is done by the basic_stringstream object, and the basic_stringstream class template is defined in the sstream header, so you need an #include directive for that. A basic_stringstream <TCHAR> object is a stream that transfers the data that you write to it to a string buffer storing characters of type TCHAR. This is very useful for formatting operations. Here, you set the flags for the ss object to transfer a floating-point value to the underlying buffer in a fixed-point representation instead of the default scientific representation. The first argument to the setf() function is the flags to be set, and the second argument is the flags to be unset. Calling the precision() function for ss with the argument as 2 causes floating-point values to have two decimal places after the point. You then write the time value as ss, along with the descriptive text.

You update the status bar with the time string by calling the SendMessage() function. The last argument to the function calls the str() function for ss to retrieve the contents of the stream as a string object. Calling the c_str() function for that produces a null-terminated string. The string pointer argument here has to be of type LPARAM, so you cast the pointer for this string to type LPARAM.

The last step is to amend the handling of the WM_PAINT message in the WndProc() function to use the timer:

```
case WM_PAINT:
    hdc = BeginPaint(hWnd, &ps);
    // TODO: Add any drawing code here...
    timer.StartTimer();
    if(parallel)
    {
        DrawSetParallel(hWnd);
    }
    else
    {
        DrawSet(hWnd);
    }
    UpdateStatusBarTime(hWnd, timer.StopTimer());
    EndPaint(hWnd, &ps);
    break;
```

You should now get the time displayed in the status bar. You can toggle between serial and parallel execution by clicking the right mouse button. This will enable you to see how much performance increase you are getting from parallel execution. I got the window shown in Figure 13-3 running parallel execution on my machine.