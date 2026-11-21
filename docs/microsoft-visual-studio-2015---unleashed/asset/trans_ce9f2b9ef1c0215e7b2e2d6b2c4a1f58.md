

```csharp
private void ShowMessageBox(object sender, EventArgs e)
{
    //Show a MessageBox to prove we were here
    IVsUIShell uiShell =
    (IVsUIShell)Package.GetGlobalService(typeof(SVsUIShell));
    Guid clsid = Guid.Empty;
    int result;
    Microsoft.VisualStudio.ErrorHandler.ThrowOnFailure(
    0,
    ref clsid,
    "MyCommand1Package",
    "Hello, World!",
    string.Empty,
    0,
    OLEMSGBUTTON.OLEMSGBUTTON_OK,
    OLEMSGDEFBUTTON.OLEMSGDEFBUTTON_FIRST,
    OLEMSGICON.OLEMSGICON_INFO,
    0, //false
    out result);
}
```

此时，该包实际上什么也不做。你仍然需要实现自定义逻辑。但是，项目项模板已经实现了执行以下操作所需的大部分（如果不是全部）繁琐的样板代码：

- 将扩展集成到 IDE 中
- 通过菜单命令公开它
- 拦截适当的可扩展性事件以使扩展正常工作

此时，我们的 VSIX 项目实际上已经可以运行，因为项目项模板创建的文件中已为你包含了所有所需的集成和包装代码。

调试扩展项目将启动一个单独的 Visual Studio 实例（称为“实验实例”）；扩展将被注册并安装到该实例中。然后我们可以自由地测试扩展。

默认情况下，菜单命令将显示在 IDE 的“工具”菜单下。图 15.4 显示了在实验 Visual Studio 实例中显示的新菜单命令。图 15.5 显示了单击该菜单项的结果。

- Android
- iOS
- 管理员帐户...
- 调用 MyCommand1
- 连接到数据库...
- 连接到服务器...
- 添加 SharePoint 连接...
- 连接到 Microsoft Azure 订阅...
- SQL Server
- 代码片段管理器...
- 选择工具箱项...
- NuGet 包管理器
- Android 工具
- 适用于 Android 的 Visual Studio 模拟器...
- 扩展和更新...
- 创建 GUID
- PreEmptive Dotfuscator 和 Analytics
- Spy++ x64
- WCF 服务配置编辑器
- 外部工具...
- 导入和导出设置...
- 自定义...
- 选项...

### 图 15.4 “工具”菜单中的自定义命令条目。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_687_0.png)

### 图 15.5 自定义命令触发的消息框。

## 工具窗口

创建自定义工具窗口与创建自定义命令一样简单：只需将自定义工具窗口项目项添加到项目中即可。

图 15.6 显示了添加工具窗口模板项后的新 VSIX 项目。与之前的命令示例一样，此项目项模板将所有所需的各种文件添加到项目中。除了样板代码和集成代码以及实现工具窗口用户界面 (UI) 的类之外，你还会得到一个添加到项目中的自定义命令，该命令默认将显示工具窗口。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_688_0.png)

### 图 15.6 实现自定义工具窗口的 VSIX 项目。

工具窗口无非是使用 XAML 实现其 UI 的用户控件。（我们在第 21 章“构建 WPF 应用程序”和第 23 章“开发 Windows 应用商店应用程序”中介绍了 XAML 的核心概念。）

图 15.7 显示了作为 IDE 中扩展运行的默认工具窗口。自定义工具窗口默认通过“视图” > “其他窗口”菜单启动。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_689_0.png)

### 图 15.7 在 Visual Studio 中作为扩展运行的基本自定义工具窗口。

要更改工具窗口 UI，请编辑用户控件类（在此示例中，ToolWindow1Control 定义在 ToolWindow1Control.xaml 和 ToolWindow1Control.xaml.cs 文件中）。

现在你有了一组可用作基线的代码，准备好检查源代码以了解扩展的整体结构和布局。

## 扩展的结构

正如我们所见，VSIX 扩展项目由几个不同的文件组成，这些文件是通过添加可扩展性项目项生成的。核心包类文件包含我们包的逻辑。

因为包是动态链接库 (DLL)，所以 VSIX 项目是类库项目。创建的核心代码文件实现了一个名为 Microsoft.VisualStudio.Shell.Package 的类。该类包含使包在 IDE 上下文中工作所需的所有接口。

回到我们的自定义命令“Hello, World”示例，清单 15.1 显示了由自定义命令项目项模板生成的核心 Package 类。

### 清单 15.1 由自定义命令项目项生成的包代码

```csharp
using System;
using System.Diagnostics;
using System.Globalization;
namespace HelloWorldExtension
{
    /// <summary>
    /// This is the class that implements the package exposed by this assembly.
    /// </summary>
    /// <remarks>
    /// <para>
    /// The minimum requirement for a class to be considered a valid package for Visual Studio is to implement the IVsPackage interface and register itself with the shell. This package uses the helper classes defined inside the Managed Package Framework (MPF) to do it: it derives from the Package class that provides the implementation of the IVsPackage interface and uses the registration attributes defined in the framework to register itself and its components with the shell. These attributes tell the pkgdef creation utility what data to put into the .pkgdef file.
    /// </para>
    /// <para>
    /// To get loaded into VS, the package must be referred by &lt;Asset Type="Microsoft.VisualStudio.VsPackage" ...&gt; in .vsixmanifest file.
    /// </para>
    /// </remarks>
    [PackageRegistration(UseManagedResourcesOnly = true)]
    // Info on this package for Help/About
    [InstalledProductRegistration("#110", "#112", "1.0", IconResourceID = 400)]
    [ProvideMenuResource("Menus.ctmenu", 1)]
    [Guid(MyCommand1PackageGuids.PackageGuidString)]
    [SuppressMessage("StyleCop.CSharp.DocumentationRules", "SA1650:ElementDocumentationMustBeSpelledCorrectly", Justification = "pkgdef, VS and vsixmanifest are valid VS terms")]
    public sealed class MyCommand1Package : Package
    {
        /// <summary>
        /// Initializes a new instance of the <see cref="MyCommand1"/> class.
        /// </summary>
        public MyCommand1Package()
        {
            // Inside this method you can place any
            // initialization code that does not require any Visual
            // Studio service
            // because at this point the package object is created but
            // not sited yet inside Visual Studio environment.
            // The place to do all the other
            // initialization is the
            // Initialize method.
        }

        #region Package Members

        /// <summary>
        /// Initialization of the package; this method
        /// is called right
        /// after the package is sited, so this is the place
        /// where you can put all the initialization
        /// code that relies on
        /// services provided by Visual Studio.
        /// </summary>
        protected override void Initialize()
        {
            MyCommand1.Initialize(this);
            base.Initialize();
        }

        #endregion
    }
}
```

首先要注意的是，你的包类（默认将以你添加的项目项命名）继承自 `Package` 类：
单击此处查看代码图像

`public sealed class MyCommand1Package : Package`

`Package` 类反过来实现了 `IVsPackage` 接口，该接口提供在 IDE 中公开包及其功能所需的功能。

此接口为包提供事件粘合剂。它负责构成加载项生命周期的所有事件。

除了 `Package` 类本身之外，包项目中还创建了其他文件。有用于定义字符串和位图资源的资源文件，以及一个 .vsct 文件和定义包重要命令的代码文件。

## 定义和响应命令

与基于包的扩展交互的主要方式之一是向其发出命令（可能是通过 Visual Studio 菜单或工具栏按钮按下事件）。在 VSPackage 环境中，命令无非是触发操作的发送给扩展的消息。例如，如果我们有一个扩展用于计算代码编辑器窗口中可执行代码的总行数，我们可能会通过命令触发该计算。或者，如果我们的扩展能够打印加载到 Visual Studio 中的文件，我们将通过打印命令启动打印。

清单 15.2 显示了与我们的“Hello, World”自定义命令项目一起生成的命令文件代码。

### 清单 15.2 由自定义命令项目项生成的命令类

单击此处查看代码图像

```csharp
using System;
using System.ComponentModel.Design;
using System.Globalization;
using Microsoft.VisualStudio.Shell;
using Microsoft.VisualStudio.Shell.Interop;

namespace HelloWorldExtension
{
    /// <summary>
    /// Command handler
    /// </summary>
    internal sealed class MyCommand1
    {
        /// <summary>
        /// Command ID.
        /// </summary>
        public const int CommandId = 0x0100;

        /// <summary>
        /// Command menu group (command set GUID).
        /// </summary>
        public static readonly Guid MenuGroup =
            new Guid("00527dbc-b05f-4ba5-b30b-b780795bbcf6");

        /// <summary>
        /// VS Package that provides this command, not
        /// </summary>
        private readonly Package package;

        /// <summary>
        /// Initializes a new instance of the <see cref="MyCommand1"/> class.
        /// Adds our command handlers for menu
        (commands must exist
```

