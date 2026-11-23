

![](img/70ec1e507fa16a933b9a183760a019c9_1467_0.png)

图 A-5

![](img/70ec1e507fa16a933b9a183760a019c9_1467_1.png)

图 A-6

你可以在应用程序中使用本附录稍后介绍的新命令链接控件来创建盾牌图标。

当用户单击带有盾牌图标的控件时，会显示一个提升提示。根据被提升的应用程序类型，提升提示也有所不同。系统区分了随 Windows 一起交付的应用程序（在 Windows 7 的默认设置下，根本不显示此提示）、包含证书的应用程序以及不包含证书的应用程序。当然，对于不包含证书的应用程序，提示会通过彩色高亮并加粗标记未知发布者来特别强调。

## 目录结构

Windows 的目录结构在 Windows Vista 中发生了变化，并且这种新结构延续到了 Windows 7。不再有 `c:\Documents and Settings\username` 目录。它已被新文件夹 `c:\Users\username\` 取代。Windows XP 定义子目录 My Documents 来存储用户特定数据。Windows 7 则定义为 `c:\Users\username\Documents`。

如果你只是遵循简单的规则，即不在程序中使用硬编码的路径值，那么实际文件夹位于何处并不重要。无论如何，不同语言版本的 Windows 中文件夹也是不同的。对于特殊文件夹，请使用 Environment 类和 SpecialFolder 枚举：

```
string folder = Environment.GetFolderPath(Environment.SpecialFolder.Personal);
```

下表描述了 SpecialFolder 枚举定义的部分文件夹。

| 内容 | SPECIALFOLDER 枚举 | WINDOWS 7 默认目录 |
|---|---|---|
| 用户特定文档 | Personal | C:\Users\<User>\Documents |
| 漫游用户的用户特定数据 | ApplicationData | C:\Users\<User>\AppData\Roaming |
| 本地系统的用户特定数据 | LocalApplicationData | C:\Users\<User>\AppData\Local |
| 程序文件 | ProgramFiles | C:\Program Files |
| 不同程序之间共享的程序文件 | CommonProgramFiles | C:\Program Files\Common Files |
| 所有用户共用的应用程序数据 | CommonApplicationData | C:\ProgramData |

> 注销时，漫游目录的内容会被复制到服务器，因此如果用户登录到不同的系统，相同的内容会被复制过来，从而在用户访问的所有系统上可用。

使用特殊文件夹时，必须注意普通用户对程序文件目录没有写入权限。你可以从应用程序将用户特定数据写入 LocalApplicationData，或者对于漫游用户，写入 ApplicationData。应在不同用户之间共享的数据可以写入 CommonApplicationData。

## 新控件和对话框

Windows Vista 和 Windows 7 提供了几个新控件。命令链接控件是 Button 控件的扩展，并与其他几个控件结合使用。任务对话框是新一代的 MessageBox，并且还提供了用于打开和保存文件的新对话框。

### 命令链接

命令链接控件是 Windows Button 控件的扩展。命令链接包含可选的图标和注释文本。此控件通常用于任务对话框和向导中，并且比带有“确定”和“取消”上下文的按钮控件提供更多信息。

对于 .NET 应用程序，你可以使用 Windows API Code Pack 创建命令链接控件。如果你将 Microsoft.WindowsAPICodePack.Shell 项目添加到解决方案中，则可以将 Windows 窗体 CommandLink 控件从工具箱添加到 Windows 窗体应用程序中。CommandLink 类派生自 System.Windows.Forms.Button 类。命令链接是原生 Windows 按钮的扩展，并定义了额外的 Windows 消息和一种新的按钮配置样式。包装类 CommandLink 发送 Windows 消息 BCM_SETNOTE 和 BCM_SETSHIELD，并设置样式 BS_COMMANDLINK。除了 Button 类的成员之外，额外提供的公共方法和属性是 NoteText 和 ShieldIcon。

以下代码段创建了一个新的命令链接控件，该控件设置了 NoteText 和 ShieldIcon。图 A-7 显示了运行时配置好的命令链接。

![](img/70ec1e507fa16a933b9a183760a019c9_1469_0.png)

```
this.commandLink1 = new Microsoft.WindowsAPICodePack.Controls.
this.commandLink1.FlatStyle = System.Windows.Forms.FlatStyle.System;
this.commandLink1.Location = new System.Drawing.Point(44, 54);
this.commandLink1.Name = "commandLink1";
this.commandLink1.NoteText = "Clicking this command requires * + administrative rights";
this.commandLink1.ShieldIcon = true;
this.commandLink1.Size = new System.Drawing.Size(193, 121);
this.commandLink1.TabIndex = 0;
this.commandLink1.UseVisualStyleBackColor = true;
this.commandLink1.Click += new System.EventHandler(this.OnClickCommandLink);
```

代码片段 WindowsFormsCommandLink/Form1.Designer.cs

对于 WPF，命令链接被重新定义为 WPF 用户控件。此控件位于命名空间 Microsoft.WindowsAPICodePack.Controls.WindowsPresentationFoundation 中，名称为 CommandLink。Icon 属性允许你指定 IconSource，Link 属性指定主文本的值，Note 属性指定附加文本的值。图 A-8 显示了此命令链接的结果。

![](img/70ec1e507fa16a933b9a183760a019c9_1469_1.png)

```
<shell:CommandLink Icon="Images/Globe.ico" x:Name="commandLink1"
Text="Browse the Web"
Note="Find out more on the World Wide Web."
Click="OnBrowse" Margin="5" Height="57"
VerticalAlignment="Top"
HorizontalAlignment="Center" />
```

代码片段 WPFCommandLink/MainWindow.xaml

### 任务对话框

任务对话框是取代旧消息框的新一代对话框。任务对话框是新公共控件的一部分。Windows API 定义了 TaskDialog 和 TaskDialogIndirect 函数来创建任务对话框。TaskDialog 允许你创建简单对话框；TaskDialogIndirect 用于创建更复杂的对话框，这些对话框包含命令链接和展开的内容。

使用 Windows API Code Pack 时，对 TaskDialogIndirect() 的原生 API 调用通过 P/Invoke 进行包装：

```
[DllImport(Comdlg32Names.Comdlg32, CharSet = CharSet.Auto,
SetLastError = true)]
internal static extern HRESULT TaskDialogIndirect(
[In] TASKDIALOGCONFIG pTaskConfig,
[Out] out int pnButton,
[Out] out int pnRadioButton,
[MarshalAs(UnmanagedType.Bool)] out bool pfVerificationFlagChecked);
```

TaskDialogIndirect() 的第一个参数定义为 TASKDIALOGCONFIG 类，它映射到原生 API 调用的相同结构：

```
[StructLayout(LayoutKind.Sequential, CharSet = CharSet.Auto, Pack = 4)]
internal class TASKDIALOGCONFIG
{
    internal uint cbSize;
    internal IntPtr hwndParent;
    internal IntPtr hInstance;
    internal TASKDIALOG_FLAGS dwFlags;
    internal TASKDIALOG_COMMON_BUTTON_FLAGS dwCommonButtons;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszWindowTitle;
    internal TASKDIALOGCONFIG_ICON_UNION MainIcon;
    // NOTE: 32-bit union field, holds pszMainIcon as well
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszMainInstruction;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszContent;
    internal UINT cButtons;
    internal IntPtr pButtons; // Ptr to TASKDIALOG_BUTTON structs
    internal int nDefaultButton;
    internal UINT cRadioButtons;
    internal IntPtr pRadioButtons; // Ptr to TASKDIALOG_BUTTON structs
    internal int nDefaultRadioButton;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszVerificationText;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszExpandedInformation;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszExpandedControlText;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszCollapsedControlText;
    internal TASKDIALOG_COMMON_BUTTON_FLAGS dwCommonButtons;
    // NOTE: 32-bit union field, holds pszFooterIcon as well
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszFooter;
    internal PFTASKDIALOGCALLBACK pCallback;
    internal UINT_PTR lpCallbackData;
    internal UINT cxWidth;
}
```

要将新版本的公共控件与 WPF 应用程序一起使用，必须添加引用公共控件库 6.0 版的应用清单：

```
<?xml version="1.0" encoding="utf-8"?>
<asmv1:assembly manifestVersion="1.0" xmlns="urn:schemas-microsoft-com:asm.v1"
    xmlns:asmv1="urn:schemas-microsoft-com:asm.v1"
    xmlns:asmv2="urn:schemas-microsoft-com:asm.v2"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<assemblyIdentity version="1.0.0.0" name="MyApplication.app"/>
<dependency>
<dependentAssembly>
<assemblyIdentity type="win32"
    name="Microsoft.Windows.Common-Controls"
    version="6.0.0.0"
    processorArchitecture="*"
    publicKeyToken="6595b64144ccf1df"
    language="*" />
</dependentAssembly>
</dependency>
</asmv1:assembly>

