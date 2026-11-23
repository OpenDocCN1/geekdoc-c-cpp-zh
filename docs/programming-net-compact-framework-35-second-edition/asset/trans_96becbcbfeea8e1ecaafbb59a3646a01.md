

```
[ MarshalAs( UnmanagedType.ByValTStr, SizeConst=MAX_PATH)]
public string cFileName;
};

public const int MAX_PATH = 260;
```

我们有一个指向数据的指针，但由于 C#（以及所有 .NET 语言）的严格类型检查，我们无法直接访问 IntPtr 引用的数据。相反，我们需要 Marshal 类的帮助。

Marshal 类位于 System.Runtime.InteropServices 命名空间中，并在桌面 .NET Framework 和 .NET Compact Framework 中均受支持。此类提供用于在托管内存和非托管内存之间移动数据的静态函数。我们调用下面代码中定义的 Marshal.PtrToStructure 函数，以从一块非托管内存中创建类型为 CE_FIND_DATA 的托管对象：

```csharp
public static object PtrToStructure(
 IntPtr ptr, Type structureType );
```

PtrToStructure 函数接受一个 IntPtr 指针和要创建的对象类型，然后分配并初始化请求的对象。此函数提供了从非托管内存创建 .NET 对象所需的“秘诀”。以下是我们在 FindProgramsFaster 示例程序中调用 PtrToStructure 函数的方式：

```csharp
IntPtr pfd = pfdAllFiles;
// . . .
Rapi.CE_FIND_DATA fd = // Output .NET object
 (Rapi.CE_FIND_DATA) // Always cast this
 Marshal.PtrToStructure( // The function
 pfd, // Input Win32 ptr
 typeof(Rapi.CE_FIND_DATA)); // Output type
```

如上所述，此函数读取数组的单个成员以提供单个文件的数据。我们通过将以下调用放入循环中并递增指针来读取数组中的所有元素，以访问数组的每个元素，如下所示：

```csharp
// Get ready for next loop.
pfd = (IntPtr)((int)pfd + Marshal.SizeOf(fd));
```

### Marshal.SizeOf 方法

此代码展示了 Marshal.SizeOf 方法，它类似于 C/C++ 的 sizeof 运算符。

在遍历完数组的所有元素后，必须释放由 CeFindAllFiles 函数分配的内存。我们不调用 Marshal 类方法；相反，我们调用一个专门用于释放由 CeFindAllFiles（和 CeFindAllDatabases）分配的内存的 RAPI 函数，即 CeRapiFreeBuffer 函数，如下所示：

```csharp
// Free memory returned by CeFindAllFiles.
Rapi.CeRapiFreeBuffer(pfdAllFiles);
```

清单 9.8 展示了在 FindProgramsFaster 示例程序上下文中这些调用。

### 清单 9.8：来自 FindProgramsFaster 的 AddProgramsInDirectory 函数

```csharp
// <summary>
// AddProgramsInDirectory - Recursive function to search
// into directory tree
// </summary>
// <param name="strDir">Starting directory</param>
// <returns>returns</returns>
private bool AddProgramsInDirectory(string strDir)
{
    Trace.WriteLine("FindPrograms: " +
        "AddProgramsInDirectory (" + strDir + ")");

    // Update status bar through delegate function.
    strBuffer = "Searching in " + strDir + " ...";
    itReason = INVOKE_FINDFILES.STATUS_MESSAGE;
    m_ctlInvokeTarget.Invoke(m_deleCallback);

    // As we add programs, store directory names.
    ArrayList alDirectories = new ArrayList();

    // Start our search.
    string strSearch = strDir + "*.*";

    IntPtr pfdAllFiles = IntPtr.Zero; // Return pointer.
    int cFound = 0; // Return count of files.

    // This call looks for all files in current directory.
    Rapi.CeFindAllFiles(strSearch,
        Rapi.FAF_FAF_ATTRIBUTES |
        Rapi.FAF_FAF_NAME,
        ref cFound,
        ref pfdAllFiles);

    // Loop through all files found.
    IntPtr pfd = pfdAllFiles;
    while (cFound > 0)
    {
        // Here is the secret sauce. This function uses a
        // Win32 pointer to create a .NET object.
        //
        Rapi.CE_FIND_DATA fd = // Output .NET object
            (Rapi.CE_FIND_DATA) // Allows cast this
            Marshal.PtrToStructure( // The function
            pfd, // Input Win32 ptr
            typeof(Rapi.CE_FIND_DATA)); // Output type

        string strFileName = fd.cFileName;
        int iFlag = (int)
            Rapi.FILE_ATTRIBUTE.FILE_ATTRIBUTE_DIRECTORY;
        if ((fd.dwFileAttributes & iFlag) == iFlag)
        {
            alDirectories.Add(strDir + fd.cFileName);
        }
        else
        {
            if (strFileName.EndsWith(".EXE") ||
                strFileName.EndsWith(".exe"))
            {
                m_cFiles++;
                strBuffer = strDir + fd.cFileName;
                itReason = INVOKE_FINDFILES.FINDFILE_NEWFILE;
                m_ctlInvokeTarget.Invoke(m_deleCallback);
            }
        }

        // Get ready for next loop.
        pfd = (IntPtr)((int)pfd + Marshal.SizeOf(fd));
        cFound--;
    }

    // Free memory returned by CeFindAllFiles.
    Rapi.CeRapiFreeBuffer(pfdAllFiles);

    if (bThreadContinue && m_bIncludeSubDirs)
    {
        foreach (string str in alDirectories)
        {
            AddProgramsInDirectory(str + "\\");
        }
    }

    return true;
}
```

## 9.2.2 远程访问设备注册表项

Windows CE 对象存储区除了文件系统之外还包含一个注册表，并且位于文件系统之外。本章前面的表 9.1 总结了 rapi.h 中的十个注册表函数。与桌面 Windows 一样，注册表提供了一种用于存储键名/值对的层次结构。注册表有许多用途和许多用户，包括操作系统、设备驱动程序和应用程序。注册表充当微小数据块的中央存储库，这些数据如果放在文件中可能会丢失。

如果您以前未使用过注册表函数，可以使用注册表编辑工具大致了解注册表的基本布局。这样的工具之一 regedit.exe 随每个 32 位版本的 Microsoft Windows 一起提供。通过在“运行”对话框中键入其名称来运行此工具。另一个注册表工具，远程注册表编辑器，可让您查看 Windows CE 设备的注册表。此第二个工具随 Visual Studio 一起提供。

图 9.2 显示远程注册表编辑器正在查看 Windows CE 设备的一些注册表内容。

远程注册表编辑器的左侧面板显示注册表键的层次结构。您可以通过将键名连接起来，并使用反斜杠 (\\) 字符将它们相互分隔（就像对待文件系统层次结构一样）来标识特定的注册表键。图 9.2 中远程注册表编辑器的状态栏给出了一个示例——HKEY_LOCAL_MACHINE\\init。远程注册表编辑器的右侧面板显示与所选注册表键关联的所有值。要访问注册表中的值，请使用一组函数打开一个键（在左侧面板中）。然后使用第二组函数读取和写入值（右侧面板的内容）。完成后，必须关闭打开的任何键。

正如远程注册表编辑器所示，注册表包含多个层次结构。您可以使用特殊的“魔法数字”来标识每个层次结构的顶部。这些魔法数字的 C# 定义如下所示：

```csharp
public static IntPtr HKEY_CLASSES_ROOT =
    new IntPtr(unchecked((int)0x80000000));
public static IntPtr HKEY_CURRENT_USER =
    new IntPtr(unchecked((int)0x80000001));
public static IntPtr HKEY_LOCAL_MACHINE =
    new IntPtr(unchecked((int)0x80000002));
public static IntPtr HKEY_USERS =
    new IntPtr(unchecked((int)0x80000003));
```

在 C# 中需要 unchecked 关键字来防止溢出异常，因为初始化值超出了有符号整数的有效值范围。

通过调用 CeRegOpenKeyEx RAPI 函数打开现有注册表键。此函数的 P/Invoke 定义如下所示：

```csharp
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeRegOpenKeyEx (IntPtr hKey, string lpszSubKey,
int Reserved1, int Reserved2, ref IntPtr phkResult);
```

可以设置为 0 的值名为 Reserved。CeRegOpenKeyEx 函数的返回值是最后一个输入参数 phkResult。以下是如何调用此函数以获取 HKEY_LOCAL_MACHINE\init 注册表节点的键：

```csharp
IntPtr hkeyInit = IntPtr.Zero;

int iResult = Rapi.CeRegOpenKeyEx(Rapi.HKEY_LOCAL_MACHINE, "init",
 0, 0, ref hkeyInit);
```

打开注册表键的另一种方法是调用 CeRegCreateKeyEx 函数。正如名称所示，如果命名节点不存在，此函数还会创建一个键。

```csharp
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeRegCreateKeyEx (IntPtr hkey, string lpszSubKey,
 int Reserved, int Reserved2, int Reserved3, int Reserved4,
 int Reserved5, ref IntPtr phkResult,
 ref REGDISP lpwdDisposition);
```

最后一个参数 lpwdDisposition 提供一个返回值，包含有关键是否已存在或已创建的信息。我们的库 YaoDurant.Win32.Rapi.dll 具有一个枚举，包含此参数的两个可能值：

```csharp
public enum REGDISP
{
 REG_CREATED_NEW_KEY = 0x00000001,
 REG_OPENED_EXISTING_KEY = 0x00000002,
 }
```

打开键后，可以通过调用 CeRegQueryValueEx 函数读取注册表值，并使用 CeRegSetValueEx 函数写入值。我们为每个函数有多个定义，以容纳可以写入注册表的不同类型（整数、字符串和二进制）（这些定义针对最常见的类型）。清单 9.9 显示了我们定义的用于调用 CeRegQueryValueEx 函数的各种重载的 P/Invoke 包装器。

### 清单 9.9：RAPI 注册表查询函数的 P/Invoke 包装器

```csharp
[DllImport("rapi.dll", CharSet=CharSet.Unicode)]
public static extern
int CeRegQueryValueEx (IntPtr hkey, string lpValueName,
```

