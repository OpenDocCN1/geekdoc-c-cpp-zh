would not get the right results because the managed-code type is one byte. When marshaling, you must use a signed (32-bit) integer for the Win32 BOOL type. For example, the Win32 IsWindow function, which tells you whether a window handle is valid, is defined as follows:

```
BOOL IsWindow(HWND hWnd);
```

The equivalent P/Invoke declaration is:

```
[DllImport("coredll.dll")]
public static extern int IsWindow(IntPtr hWnd);
```

# 3.3.2.2 Signed versus Unsigned Integers

Table 3.3 lists both signed and unsigned integers. We recommend that you avoid using unsigned types when building P/Invoke declarations. The reason is that the CLI supports only signed integers (except for the 1-byte integer, in which case only the unsigned 1-byte integer is supported).

Visual Basic, for example, does not support unsigned integers. You may have noticed this fact from Table 3.3, which omits Visual Basic aliases for such aliases as UInt32 and UInt16, among others, because such aliases do not exist. Avoiding unsigned integers helps promote interoperability between C# and Visual Basic programs.

This is a simple recommendation, but if you examine the Win32 API, you see how widespread unsigned integers are. Many Win32 functions and data structures contain 16-bit unsigned integers (the Win32 WORD type) and 32-bit unsigned integers (the Win32 DWORD type). In other words, in making the move from a Win32 type to a CLI-compatible type, you may be forced to convert unsigned integers to signed integers. You may need to use the C# unchecked keyword to avoid overflow errors, as detailed in the sidebar, The C# unchecked Keyword.

# 3.3.2.3 The C# long Type

Programmers who are coming to C# programming with a background in C or C++ should note that a long in C# is different from a long in C/C++. In C#, long is a 64-bit integer, while long in C/C++ is a 32-bit integer. A 32-bit integer in C# is an int.

# 3.3.3 Passing Parameters by Value versus by Reference

An important part of every P/Invoke declaration involves deciding whether to pass a parameter by value or by reference. These terms are specific to