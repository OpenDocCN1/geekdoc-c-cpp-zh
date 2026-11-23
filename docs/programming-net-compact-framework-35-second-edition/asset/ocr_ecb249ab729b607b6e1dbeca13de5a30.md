```
public int dwLength;
public int dwMemoryLoad;
public int dwTotalPhys;
public int dwAvailPhys;
public int dwTotalPageFile;
public int dwAvailPageFile;
public int dwTotalVirtual;
public int dwAvailVirtual;
};
```

Declaring MEMORYSTATUS as a class makes it a reference type. To accommodate this object in calls to the GlobalMemoryStatus function, we change the P/Invoke declaration for the function:

```
[DllImport("coredll.dll")]
public static extern
void GlobalMemoryStatus(MEMORYSTATUS lpBuffer);
```

The change involves removing the ref keyword so that the parameter is now a by-value parameter. We must also remove that keyword when we call the function, as shown here:

```
MEMORYSTATUS ms = new MEMORYSTATUS();
ms.dwLength = Marshal.SizeOf(ms);
GlobalMemoryStatus(ms);
```

# 3.3.7 Arrays

Arrays get passed by value and not by reference, which—as in the case with strings described earlier—is somewhat counterintuitive for some programmers. From the .NET perspective, however, arrays are inherently reference types, so it is the value—a pointer—that gets passed. The underlying native code sees a pointer to the first element of the array, and then it is up to the managed code to figure out what to do with that pointer.

Table 3.4 summarizes the supported array types that can be passed to Win32 functions. The table shows that P/Invoke in the .NET Compact Framework supports passing arrays of all types of integers, but not passing arrays of strings.

When dealing with character data, notice that there are several ways to pass an array of characters to native code. In the .NET Compact Framework, the Char [] array can be used to pass an array of Unicode characters. An SByte [] array can be used to pass non-Unicode characters (sometimes called ANSI but more correctly referred to as single- and multibyte characters). A String implicitly contains a character array, and when we pass a