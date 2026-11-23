

随参数一起传递。Reverse 方法反转跨度的内容。IndexOf 方法返回随参数一起传递的跨度的索引（代码文件 SpanSample/Program.cs）：

```
private static void SpanExtensions()
{
    Console.WriteLine(nameof(SpanExtensions));
    Span<int> span1 = new int[] { 1, 5, 5, 11, 71, 22, 19, 21, 33 }.AsSpan();
    Span<int> span2 = span1.Slice(3, 4);
    bool overlaps = span1.Overlaps(span2);
    Console.WriteLine($"{nameof(overlaps)}: {overlaps}");
    span1.Reverse();
    Console.WriteLine($"{nameof(span1)} reversed: {string.Join(", ", span1.ToArray())}");
    Console.WriteLine($"{nameof(span2)} (a slice) after reversing span1: " +
        $"{string.Join(", ", span2.ToArray())}");
    int index = span1.IndexOf(span2);
    Console.WriteLine($"{nameof(index)} of span2 in span1: {index}");
    Console.WriteLine();
}
```

运行程序会生成以下输出：

```
SpanExtensions
span1 overlaps span2: True
span1 reversed: 33, 21, 19, 22, 71, 11, 5, 5, 1
span2 (a slice) after reversing span1: 22, 71, 11, 5
index of span2 in span1: 3
```

为 Span 类型定义的其他扩展方法包括 StartsWith（用于检查跨度是否以另一个跨度的序列开头）、SequenceEqual（用于比较两个跨度的序列）、SequenceCompareTo（用于对序列进行排序）以及 LastIndexOf（用于从跨度末尾开始返回第一个匹配的索引）。

## 平台调用

.NET 中并非所有 Windows API 调用的功能都可用。这不仅适用于旧的 Windows API 调用，也适用于非常新的功能。也许你编写过一些导出非托管方法的 DLL，并且希望也能从 C# 中使用它们。

若要重用不包含 COM 对象（仅包含导出函数）的非托管库，可以使用平台调用（P/Invoke）。使用 P/Invoke 时，CLR 会加载包含应调用函数的 DLL 并封送参数。

若要使用非托管函数，首先必须确定函数的导出名称。可以使用带有 /exports 选项的 dumpbin 工具来完成此操作。

例如，命令

```
dumpbin /exports c:\windows\system32\kernel32.dll | more
```

列出 DLL kernel32.dll 中的所有导出函数。在示例中，你将使用 CreateHardLink Windows API 函数为现有文件创建硬链接。使用此 API 调用，只要文件名位于同一硬盘上，就可以有多个文件名引用同一文件。.NET Core 中不可用此 API 调用，因此必须使用平台调用。

若要调用本机函数，必须定义具有相同参数数量的 C# 外部方法，并且非托管方法定义的参数类型必须与托管代码中的类型进行映射。

Windows API 调用 CreateHardLink 在 C++ 中的定义如下：

```
BOOL CreateHardLink(
    LPCTSTR lpFileName,
    LPCTSTR lpExistingFileName,
    LPSECURITY_ATTRIBUTES lpSecurityAttributes);
```

此定义必须映射到 .NET 数据类型。非托管代码中的返回类型是 BOOL，它简单地映射到 bool 数据类型。`LPCTSTR` 定义指向 const 字符串的长指针。Windows API 对数据类型使用匈牙利命名法。LP 是长指针，C 是 const，STR 是以 null 结尾的字符串。T 将类型标记为泛型类型，该类型将解析为 `LPCTSTR`（ANSI 字符串）或 `LPCWSTR`（宽 Unicode 字符串），具体取决于编译器针对 32 位或 64 位的设置。C 字符串映射到 .NET 类型 `String`。`LPSECURITY_ATTRIBUTES` 是指向类型为 `SECURITY_ATTRIBUTES` 的结构的长指针。因为可以向此参数传递 NULL，因此将此类型映射到 `IntPtr` 是可以的。此方法的 C# 声明必须标记有 extern 修饰符，因为 C# 代码中没有此方法的实现。相反，该方法的实现在 `kernel32.dll` 中，它是操作系统的一部分。.NET 声明 `CreateHardLink` 中的 `MarshalAs` 特性类型为 `bool`，而本机方法 `CreateHardLink` 返回 BOOL，因此一些额外的说明很有用。因为 C++ 中有不同的布尔数据类型（例如，本机 `bool` 和 Windows 定义的 `BOOL`，它们具有不同的值），特性 `[MarshalAs]` 指定 .NET 类型 `bool` 应该映射到哪种本机类型：

```
[DllImport("kernel32.dll", SetLastError = true),
 EntryPoint = "CreateHardLink", CharSet = CharSet.Unicode]
[return: MarshalAs(UnmanagedType.Bool)]
public static extern bool CreateHardLink(string newFileName,
    string existingFileName, IntPtr securityAttributes);
```

> 注意 网站 http://www.pinvoke.net 对从本机代码到托管代码的转换非常有帮助。

可以使用特性 `[DllImport]` 指定的设置在下表中列出。

| DllImport 属性或字段 | 说明 |
| :--- | :--- |
| EntryPoint | 可以为函数的 C# 声明指定与非托管库中不同的名称。非托管库中方法的名称在字段 EntryPoint 中定义。 |
| CallingConvention | 取决于用于编译非托管函数的编译器或编译器设置，可以使用不同的调用约定。调用约定定义如何处理参数以及将参数放在堆栈的何处。可以通过设置枚举值来定义调用约定。Windows API 通常在 Windows 操作系统上使用 StdCall 调用约定，在 Windows CE 上使用 Cdecl 调用约定。将值设置为 CallingConvention.Winapi 适用于 Windows 和 Windows CE 环境中的 Windows API。 |
| CharSet | 字符串参数可以是 ANSI 或 Unicode。使用 CharSet 设置，可以定义字符串的处理方式。CharSet 枚举定义的可能值为 Ansi、Unicode 和 Auto。CharSet.Auto 在 Windows NT 平台上使用 Unicode，在 Microsoft 的旧操作系统上使用 ANSI。 |
| SetLastError | 如果非托管函数通过使用 Windows API SetLastError 设置错误，可以将 SetLastError 字段设置为 true。这样，之后就可以使用 Marshal.GetLastWin32Error 读取错误号。 |

为了使 CreateHardLink 方法在 .NET 环境中更易于使用，应遵循以下准则：

- 创建名为 NativeMethods 的内部类，用于封装平台调用方法调用。
- 创建一个公共类，以向 .NET 应用程序提供本机方法功能。
- 使用安全特性来标记所需的安全性。

在以下示例中，类 FileUtility 中的公共方法 CreateHardLink 是 .NET 应用程序可以使用的方法。与本机 Windows API 方法 CreateHardLink 相比，此方法的文件名参数顺序相反。第一个参数是现有文件的名称，第二个参数是新文件。这与框架中的其他类（例如 File.Copy）类似。由于用于传递新文件名安全特性的第三个参数在此实现中未使用，因此公共方法只有两个参数。返回类型也已更改。它不是通过返回值 false 来返回错误，而是引发异常。在发生错误时，非托管方法 CreateHardLink 会使用非托管 API SetLastError 设置错误号。若要从 .NET 读取此值，[DllImport] 字段 SetLastError 设置为 true。在托管方法 CreateHardLink 中，使用 System.ComponentModel 命名空间中的 Win32Exception 类。该类接受构造函数中的错误号，并返回本地化的错误消息。在发生错误时，会引发类型为 IOException 的异常，该异常具有类型为 Win32Exception 的内部异常。公共方法 CreateHardLink 上应用了 FileIOPermission 特性，用于检查调用方是否具有所需权限（代码文件 PInvokeSampleLib/NativeMethods.cs）：

```
[SecurityCritical]
internal static class NativeMethods
{
    [DllImport("kernel32.dll", SetLastError = true,
        EntryPoint = "CreateHardLinkW", CharSet = CharSet.Unicode)]
    [return: MarshalAs(UnmanagedType.Bool)]
    private static extern bool CreateHardLink(
        [In, MarshalAs(UnmanagedType.LPWStr)] string newFileName,
        [In, MarshalAs(UnmanagedType.LPWStr)] string existingFileName,
        IntPtr securityAttributes);

    internal static void CreateHardLink(string oldFileName,
        string newFileName)
    {
        if (!CreateHardLink(newFileName, oldFileName, IntPtr.Zero))
        {
            var ex = new Win32Exception(Marshal.GetLastWin32Error());
            throw new IOException(ex.Message, ex);
        }
    }
}

public static class FileUtility
{
    [FileIOPermission(SecurityAction.LinkDemand, Unrestricted = true)]
    public static void CreateHardLink(string oldFileName,
        string newFileName)
    {
        NativeMethods.CreateHardLink(oldFileName, newFileName);
    }
}
```

此库使用以下依赖项和命名空间：

- 依赖项：
  - System.Security.Permissions

