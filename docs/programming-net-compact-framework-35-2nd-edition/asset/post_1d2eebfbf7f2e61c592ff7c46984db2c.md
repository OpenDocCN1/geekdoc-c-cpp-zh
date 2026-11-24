
Table 3.4: .NET Compact Framework P/Invoke Support for Arrays

| .NET Type | Size (in bytes) | C# Alias | VB Alias | Passing by Value | Passing by Reference |
|---|---|---|---|---|---|
| Byte[] | Varies | byte[] | Byte() | BYTE * | (No support) |
| Char[] | Varies | char[] | Char() | WCHAR * | (No support) |
| SByte[] | Varies | sbyte[] | Short() | CHAR * | (No support) |
| Int16[] | Varies | short[] | Short() | INT16 * | (No support) |
| UInt16[] | Varies | ushort[] | Short() | UINT16 * | (No support) |
| Int32[] | Varies | int[] | Integer() | INT32 * | (No support) |
| UInt32[] | Varies | uint[] | Integer() | UINT32 * | (No support) |
| String | Varies | string | String | WCHAR * | (No support) |
| String[] | Varies | string[] | String() | (No support) | (No support) |

string (which we pass by value), we are passing a pointer to an array of Unicode characters. While the .NET Compact Framework supports string parameters, there is no support for passing an array of strings as a parameter to a native function.

### 3.3.7.1 Example: Passing an Array of Integers

Consider the following C/C++ function, which accepts a pointer to an integer array, adds up the value of each integer, and returns the sum to the caller:

```
// ---------------------------------------------------------------
// AddEmUp -- Adds up numbers in an Integer array
// ---------------------------------------------------------------
extern "C"
int __declspec(dllexport) _stdcall
AddEmUp(int * pi, int count)
{
    int i;
    int sum = 0;
    for (i = 0; i < count; i++)
    {
        sum = sum + pi[i];
    }
    return sum;
}
```

The .NET Compact Framework code to declare and call this function appears next:

```
[DllImport("Interarray.dll")]
public static extern int AddEmUp(int[] pi, int count);

private void cmdAdd_Click(object sender, System.EventArgs e)
{
    int[] i = new int[] { 1, 2, 3};
    int c = AddEmUp(i, 3);

    MessageBox.Show("AddEmUp = " + c.ToString());
}
```

Just as we pass a string by value, we also pass an array by value. That value is, of course, a pointer to the array being passed. Because we pass a pointer, the parameter makes a two-way trip. Any changes made by the native code to the contents of the array are reflected in the contents of the array that appears to our managed code.

## 3.4 A Sample Program: CallWin32

Support for various data types as parameters might change in a future version of the .NET Compact Framework. For this reason, we wrote a program that calls a custom Win32 DLL with each parameter in Table 3.3 both by value and by reference. If a type is not supported, a message box appears to notify you of that fact. Figure 3.4 shows our program in action.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_132_0.png)

Figure 3.4: CallWin32 Showing a String Passed to ShowParam.dll, a Native DLL

A portion of the source to the calling program, CallWin32, appears in Listing 3.4. A fragment of the C++ source code used to create the Win32 DLL appears in the next section, in Listing 3.5. You can get the complete source code for both programs at the Web site for the book's code, www.paulyao.com/cfbook/code.

### LISTING 3.4: CallWin32.cs Code That Checks for Support in Calls by Reference and by Value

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

```
using System;
using System.Text;
using System.Windows.Forms;
using System.Runtime.InteropServices;

namespace CallWin32
{
    public class CallWin32
    {
        public const string DllName = "ShowParam.dll";

        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowBooleanByVal(Boolean b);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowBooleanByRef(ref Boolean b);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowByteByVal(Byte val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowByteByRef(ref Byte val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowSByteByVal(SByte val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowSByteByRef(ref SByte val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt16ByVal(Int16 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt16ByRef(ref Int16 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt16ByVal(UInt16 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt16ByRef(ref UInt16 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt32ByVal(Int32 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt32ByRef(ref Int32 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt32ByVal(UInt32 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt32ByRef(ref UInt32 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt64ByVal(Int64 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt64ByRef(ref Int64 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt64ByVal(UInt64 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowInt64ByRef(ref UInt64 val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowSingleByVal(float val);
        [DllImport(DllName, CharSet=CharSet.Unicode)]
        public static extern void ShowSingleByRef(ref float val);
    }
}
```

```
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowDoubleByVal(Double val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowDoubleByRef(ref Double val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowCharByVal(Char val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowCharByRef(ref Char val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowStringByVal(String val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowStringByRef(ref String val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern void ShowStringByVal(StringBuilder val);
[DllImport(DllName, CharSet=CharSet.Unicode)]
public static extern
void ShowStringByRef(ref StringBuilder val);
```

```
public static void
CallWin32Lib(String strVal, String strType, Boolean bByRef)
{
    // User selection -- Boolean
    if (strType == "Boolean")
    {
        Boolean b = true;
        if (strVal == "true") b = true;
        else if (strVal == "false") b = false;
        else
        {
            MessageBox.Show("Boolean needs true or false",
                frmMain.strApp);
            return;
        }
        if (bByRef)
        {
            ShowBooleanByRef(ref b);
        }
        else
        {
            ShowBooleanByVal(b);
        }
    }
    // User selection -- Byte
    //
    // else if (strType == "Byte")
    {
        Byte bytVal = Byte.Parse(strVal);
```

```
if (bByRef)
{
    ShowByteByRef(ref bytVal);
}
else
{
    ShowByteByVal(bytVal);
}
}
//...
// Portion omitted from book text
// ...
}
}
```

## 3.5 Writing Win32 Dynamic Link Libraries

Up to now, we have discussed how to write .NET code that calls Win32 code. But you might need to write a Win32 DLL that you can call using P/Invoke wrappers. The development tools are not the problem as much as the fact that the syntax of the C/C++ functions is a little tricky.

### Installing Native DLLs in Windows CE

Windows CE contains a large number of native DLLs, which you can access from the .NET Compact Framework by using P/Invoke. At times, you will want to call a DLL that is not already part of Windows CE. Whether you want to test a new DLL on a new smart device or test the DLL in the emulator, Visual Studio can help. You can add a native DLL to a .NET Compact Framework project, and Visual Studio then copies the DLL to your smart device (or to the emulator). Here are the steps you follow to make this happen.

Open the Visual Studio Solution Explorer. In the Solution Explorer, summon a pop-up menu with a right-click on the project name. Select the Add | Add Existing Item menu item and then browse the file system for your DLL filename. Visual Studio copies the target DLL to the project directory. When working with a DLL that is changing, we add a post-build entry in the build project to copy the target DLL to the managed code's project directory. You can see an example of this post-build copying by opening the ShowParam.dll project.
