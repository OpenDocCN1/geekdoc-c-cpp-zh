# 3.4 A Sample Program: CallWin32

Support for various data types as parameters might change in a future version of the .NET Compact Framework. For this reason, we wrote a program that calls a custom Win32 DLL with each parameter in Table 3.3 both by value and by reference. If a type is not supported, a message box appears to notify you of that fact. Figure 3.4 shows our program in action.

![](bbox=[0.32, 0.24, 0.64, 0.53])

Figure 3.4: CallWin32 Showing a String Passed to ShowParam.dll, a Native DLL

A portion of the source to the calling program, CallWin32, appears in Listing 3.4. A fragment of the C++ source code used to create the Win32 DLL appears in the next section, in Listing 3.5. You can get the complete source code for both programs at the Web site for the book's code, www.paulyao.com/cfbook/code.

# LISTING 3.4: CallWin32.cs Code That Checks for Support in Calls by Reference and by Value

```
// CallWin32.cs - Declarations and functions to call
// Win32 functions in the Win32 library ShowParam.dll
//
// File Location: \YaoDurant\CS\PlatformInvoke\CallWin32
//
// Code from _.NET Compact Framework Programming with C#_
//
// Authored by Paul Yao and David Durant.
//
```