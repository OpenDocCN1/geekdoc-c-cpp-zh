```
Console.WriteLine(ex.Message);
}
}
}
```

With native method calls, often you have to use Window handles. A Window handle is a 32-bit value where, depending on the handle types, some values are not allowed. With .NET 1.0 for handles, usually the `IntPtr` structure was used because you can set every possible 32-bit value with this structure. However, with some handle types, this led to security problems and possible threading race conditions and leaked handles with the finalization phase. That’s why, .NET 2.0 introduced the `SafeHandle` class. The class `SafeHandle` is an abstract base class for every Windows handle. Derived classes inside the `Microsoft.Win32.SafeHandles` namespace are `SafeFileHandle`, `SafeMemoryMappedFileHandle`, `SafeRegistryHandle`, and so on. As these annotations, these classes do not accept `IntPtr` or `-1` as invalid derived handle types. There are `SafeFileHandle`, `SafeWaitHandle`, `SafeNCryptHandle`, and `SafePipeHandle`, which can be used by the specific Windows API calls.

For example, to map the Windows API `CreateFile()`, you can use this declaration to return a `SafeFileHandle`. Of course, usually you could use the .NET classes `File` and `FileInfo` instead.

```
[DllImport("Kernel32.dll", SetLastError = true,
    CharSet = CharSet.Auto)]
internal static extern SafeFileHandle CreateFile(
    string fileName,
    [MarshalAs(UnmanagedType.U4)] FileAccess fileAccess,
    [MarshalAs(UnmanagedType.U4)] FileShare fileShare,
    IntPtr securityAttributes,
    [MarshalAs(UnmanagedType.U4)] FileMode creationDisposition,
    int flags,
    SafeFileHandle template);
```

> In Chapter 23, “System.Transactions,” you saw how to create a custom `SafeHandle` class to work with the transacted file API from Windows 7.

# SUMMARY

In this chapter, you have seen how the different generations of COM and .NET applications can interact. Instead of rewriting applications and components, a COM component can be used from a .NET application just like a .NET class. The tool that makes this possible is `tlbimp`, which creates a runtime callable wrapper (RCW) that hides the COM object behind a .NET facade.

Likewise, `tlbexp.exe` creates a type library from a .NET component that is used by the COM callable wrapper (CCW). The CCW hides the .NET component behind a COM facade. Using .NET classes as COM components makes it necessary to use some attributes from the namespace `System.Runtime.InteropServices` to define specific COM characteristics that are needed by the COM client.

With platform invoke, you’ve seen how native methods can be invoked by C#. Platform invoke requires redefining the native method with C# and .NET data types. After defining the mapping, you can invoke the native method as if it was a C# method. Another option for doing interop would be to use the technology It Just Works (IJW) with C++/CLI. You can read information about C++/CLI in Chapter 33, “C#, Visual Basic, C++/CLI, and F#”.