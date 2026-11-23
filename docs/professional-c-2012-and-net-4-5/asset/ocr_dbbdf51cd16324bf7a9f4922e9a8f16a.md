For example, the command:

```
dumpbin /exports c:\windows\system32\kernel32.dll | more
```

lists all exported functions from the DLL kernel32.dll. In the example, you use the CreateHardLink Windows API function to create a hard link to an existing file. With this API call, you can have several filenames that reference the same file as long as the filenames are on one hard disk only. This API call is not available from .NET Framework 4.5, so platform invoke must be used.

To call a native function, you have to define a C# external method with the same number of arguments, and the argument types that are defined with the unmanaged method must have mapped types with managed code.

The Windows API call CreateHardLink has this definition in C++:

```
BOOL CreateHardLink(
    LPCWSTR lpFileName,
    LPCWSTR lpExistingFileName,
    LPSECURITY_ATTRIBUTES lpSecurityAttributes);
```

This definition must be mapped to .NET data types. The return type is a BOOL with unmanaged code; this simply maps to the bool data type. LPCWSTR defines a long pointer to a const string. The Windows API uses the Hungarian naming convention for data types: LP is a long pointer, C is a const, and STR is a null-terminated string. The ? marks type as a generic type, and the type is resolved to either LPCSTR (an ANSI-terminated string) or LPCWSTR (a Unicode-terminated string). In C#, you can map LPCWSTR to the .NET type String. LPSECURITY_ATTRIBUTES, which is a long pointer to a struct of type SECURITY_ATTRIBUTES. Because you can pass NULL to this argument, mapping this type to IntPtr is okay. The C# declaration of this method must be marked with the extern modifier, because there’s no implementation of this method within the C# code. Instead, the method implementation is found in the DLL kernel32.dll, which is referenced with the attribute [DllImport]. The return type of the .NET declaration CreateHardLink is of type bool, and the native method CreateHardLink returns a BOOL, so some additional clarification is useful. Because there are different Boolean data types with C++ (for example, the native bool and the Windows-defined BOOL, which have different values), the attribute [MarshalAs] specifies to what native type the .NET type bool should map:

```
[DllImport("kernel32.dll", SetLastError="true",
    EntryPoint="CreateHardLink", CharSet=CharSet.Unicode)]
[return: MarshalAs(UnmanagedType.Bool)]
public static extern bool CreateHardLink(string newFileName,
    string existingFileName,
    IntPtr securityAttributes);
```

> NOTE The website http://www.pinvoke.net and the tool P/Invoke Interop Assistant, which can be downloaded from http://www.codeplex.com, are very helpful with the conversion from native to managed code.

The settings that you can specify with the attribute [DllImport] are listed in the following table.