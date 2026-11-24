

表 3.4: .NET Compact Framework 对数组的 P/Invoke 支持

| .NET 类型 | 大小（字节） | C# 别名 | VB 别名 | 按值传递 | 按引用传递 |
|---|---|---|---|---|---|
| Byte[] | 可变 | byte[] | Byte() | BYTE * | (不支持) |
| Char[] | 可变 | char[] | Char() | WCHAR * | (不支持) |
| SByte[] | 可变 | sbyte[] | Short() | CHAR * | (不支持) |
| Int16[] | 可变 | short[] | Short() | INT16 * | (不支持) |
| UInt16[] | 可变 | ushort[] | Short() | UINT16 * | (不支持) |
| Int32[] | 可变 | int[] | Integer() | INT32 * | (不支持) |
| UInt32[] | 可变 | uint[] | Integer() | UINT32 * | (不支持) |
| String | 可变 | string | String | WCHAR * | (不支持) |
| String[] | 可变 | string[] | String() | (不支持) | (不支持) |

string（按值传递），我们传递的是指向 Unicode 字符数组的指针。虽然 .NET Compact Framework 支持 string 参数，但不支持将字符串数组作为参数传递给本机函数。

### 3.3.7.1 示例：传递整数数组

请考虑以下 C/C++ 函数，它接受指向整数数组的指针，累加每个整数的值，并将总和返回给调用者：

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

用于声明和调用此函数的 .NET Compact Framework 代码如下：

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

正如我们按值传递字符串一样，我们也按值传递数组。该值当然是指向被传递数组的指针。因为我们传递的是指针，所以参数会进行双向传递。本机代码对数组内容所做的任何更改都会反映在我们托管代码中看到的数组内容中。

## 3.4 示例程序：CallWin32

各种数据类型作为参数的支持可能会在未来版本的 .NET Compact Framework 中发生变化。出于这个原因，我们编写了一个程序，该程序以按值和按引用两种方式调用带有表 3.3 中每个参数的自定义 Win32 DLL。如果某个类型不受支持，将显示一个消息框来通知您此事实。图 3.4 显示了我们程序的运行情况。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_132_0.png)

图 3.4：CallWin32 显示将字符串传递给 ShowParam.dll（一个本机 DLL）

调用程序 CallWin32 的部分源代码出现在清单 3.4 中。用于创建 Win32 DLL 的 C++ 源代码片段将出现在下一节的清单 3.5 中。您可以在本书代码的网站 www.paulyao.com/cfbook/code 上获取两个程序的完整源代码。

### 清单 3.4：CallWin32.cs 检查按引用和按值调用支持的代码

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

## 3.5 编写 Win32 动态链接库

到目前为止，我们已经讨论了如何编写调用 Win32 代码的 .NET 代码。但是，您可能需要编写一个可以使用 P/Invoke 包装器调用的 Win32 DLL。问题不在于开发工具，而在于 C/C++ 函数的语法有点棘手。

### 在 Windows CE 中安装本机 DLL

Windows CE 包含大量本机 DLL，您可以通过使用 P/Invoke 从 .NET Compact Framework 访问这些 DLL。有时，您会想要调用尚未包含在 Windows CE 中的 DLL。无论您是想在新智能设备上测试新 DLL，还是在模拟器中测试 DLL，Visual Studio 都可以提供帮助。您可以将本机 DLL 添加到 .NET Compact Framework 项目中，Visual Studio 然后将 DLL 复制到您的智能设备（或模拟器）。以下是实现此目的的步骤。

打开 Visual Studio 解决方案资源管理器。在解决方案资源管理器中，右键单击项目名称以调出弹出菜单。选择“添加 | 添加现有项”菜单项，然后浏览文件系统查找 DLL 文件名。Visual Studio 将目标 DLL 复制到项目目录。使用正在更改的 DLL 时，我们会在生成项目中添加一个生成后条目，以将目标 DLL 复制到托管代码的项目目录。您可以通过打开 ShowParam.dll 项目来查看此生成后复制的示例。

