```
LPCTSTR lpExistingFileName,
LPSECURITY_ATTRIBUTES lpSecurityAttributes);
```

This definition must be mapped to .NET data types. The return type is a BOOL with unmanaged code; this simply maps to the bool data type. `LPCTSTR` defines a long pointer to a const string. The Windows API uses the Hungarian naming convention for the data type. LP is a long pointer, C is a const, and STR is a null-terminated string. The T marks the type as a generic type, and the type is resolved to either `LPCTSTR` (an ANSI string) or `LPCWSTR` (a wide Unicode string), depending on the compiler’s settings to 32 or 64 bit. C strings map to the .NET type `String`. `LPSECURITY_ATTRIBUTES`, which is a long pointer to a struct of type `SECURITY_ATTRIBUTES`. Because you can pass NULL to this argument, mapping this type to `IntPtr` is okay. The `C#` declaration of this method must be marked with the extern modifier because there’s no implementation of this method within the C# code. Instead, the method’s implementation is in `kernel32.dll`, which is part of the operating system. The `MarshalAs` attribute in the .NET declaration `CreateHardLink` is of type `bool`, and the native method `CreateHardLink` returns a BOOL, so some additional clarification is useful. Because there are different Boolean data types with C++ (for example, the native `bool` and the Windows-defined `BOOL`, which have different values), the attribute `[MarshalAs]` specifies to what native type the .NET type `bool` should map:

```
[DllImport("kernel32.dll", SetLastError=true),
 EntryPoint="CreateHardLink", CharSet=CharSet.Unicode]
[return: MarshalAs(UnmanagedType.Bool)]
public static extern bool CreateHardLink(string newFileName,
 string existingFileName, IntPtr securityAttributes);
```

> NOTE The website http://www.pinvoke.net is very helpful with the conversion from native to managed code.

The settings that you can specify with the attribute `[DllImport]` are listed in the following table.

| DLLIMPORT PROPERTY OR FIELD | DESCRIPTION |
| :--- | :--- |
| EntryPoint | You can give the CF declaration of the function a different name than the one it has with the unmanaged library. The name of the method in the unmanaged library is defined in the field EntryPoint. |
| CallingConvention | Depending on the compiler or compiler settings that were used to compile the unmanaged function, you can use different calling conventions. The calling convention defines how the parameters are handled and where to put them on the stack. You can define the calling convention by setting an enumerable value. The Windows API usually uses the StdCall calling convention on the Windows operating system, and it uses the Cdecl calling convention on Windows CE. Setting the value to CallingConvention.Winapi works for the Windows API in both the Windows and the Windows CE environments. |
| CharSet | String parameters can be either ANSI or Unicode. With the CharSet setting, you can define how strings are managed. Possible values that are defined with the CharSet enumeration are Ansi, Unicode, and Auto. CharSet.Auto uses Unicode on the Windows NT platform, and ANSI on Microsoft’s older operating systems. |
| SetLastError | If the unmanaged function sets an error by using the Windows API SetLastError, you can set the SetLastError field to true. This way, you can read the error number after by using Marshal.GetLastWin32Error. |