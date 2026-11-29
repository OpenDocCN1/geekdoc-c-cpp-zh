

```
[ProvideMenuResource("Menus.ctmenu", 1)]
[Guid(GuidList.guidSimplePackagePkgString)]
public sealed class SimplePackagePackage : Package
{
    public SimplePackagePackage()
    {
        Trace.WriteLine(string.Format(CultureInfo.CurrentCulture,
            "Entering constructor for: {0}", this.ToString()));
    }

    protected override void Initialize()
    {
        Trace.WriteLine(string.Format(CultureInfo.CurrentCulture,
            "Entering Initialize() of: {0}", this.ToString()));
        base.Initialize();

        OleMenuCommandService mcs = GetService(typeof(IMenuCommandService))
            as OleMenuCommandService;
        if (null != mcs)
        {
            CommandID menuCommandID = new CommandID(GuidList.guidSimplePackageCmdSet,
                (int)PkgCmdIDList.cmdidExecuteSimpleCommand);
            MenuCommand menuItem = new MenuCommand(MenuItemCallback, menuCommandID);
            mcs.AddCommand(menuItem);
        }
    }

    private void MenuItemCallback(object sender, EventArgs e)
    {
        IVsUIShell uiShell = (IVsUIShell)GetService(typeof(SVsUIShell));
        Guid clsid = Guid.Empty;
        int result;
        Microsoft.VisualStudio.ErrorHandler.ThrowOnFailure(uiShell.ShowMessageBox(
            0,
            ref clsid,
            "SimplePackage*",
            string.Format(CultureInfo.CurrentCulture,
                "Inside {0}.MenuItemCallback()", this.ToString()),
            string.Empty,
            0,
            OLEMSGBUTTON.OLEMSGBUTTON_OK,
            OLEMSGDEFBUTTON.OLEMSGDEFBUTTON_FIRST,
            OLEMSGICON.OLEMSGICON_INFO,
            0,        // false
            out result));
        }
    }
}
```

代码文件 [SimplePackagePackage.cs] 可在 Wrox.com 上下载。

SimplePackagePackage 类通过继承 Microsoft.VisualStudio.Shell 命名空间中 Package 类定义的行为，并使用装饰类定义的特性，成为一个可工作的包。

Package 基类实现了 Visual Studio 将对象视为包所需的 IVsPackage 接口。该接口提供了一些管理包生命周期的方法，还提供用于访问包相关对象（如工具窗口、选项页和自动化对象）的方法。

重写的 Initialize 方法会在包通过 IVsPackage 接口成功在 Shell 中定位后被调用。此方法必须完成所有需要访问 Shell 或其他包提供的服务的初始化步骤。如果将此代码移到包构造函数中，你可能会得到 NullReferenceException，因为此时所有访问 Shell 的尝试都会失败，因为包尚未定位，实际上与任何 Shell 对象都没有联系。

在此示例中，Initialize 方法将包提供的单个菜单命令与名为 MenuItemCallback 的事件处理程序方法绑定：

```
protected override void Initialize()
{
    Trace.WriteLine(string.Format(CultureInfo.CurrentCulture,
        "Entering Initialize() of: {0}", this.ToString()));
    base.Initialize();

    // Add our command handlers for menu (commands must exist in the .vsct file)
    OleMenuCommandService mcs = GetService(typeof(IMenuCommandService))
        as OleMenuCommandService;
    if ( null != mcs )
    {
        // Create the command for the menu item.
        CommandID menuCommandID = new CommandID(GuidList.guidSimplePackageCmdSet,
            (int)PkgCmdIDList.cmdidExecuteSimpleCommand);
        MenuCommand menuItem = new MenuCommand(MenuItemCallback, menuCommandID);
        mcs.AddCommand( menuItem );
    }
}
```

首先，你调用基类（在此例中为 Package）的 Initialize 方法。查看 GetService 的调用。如果在创建 Visual Studio 包时能选择一个特别重要的方法，那么 GetService 方法可能是你的首选。此方法接受一个类型参数（将其称为服务地址），用于检索实现由地址类型指定的服务接口的服务对象。

你将获得一个 OleMenuCommandService 实例，可用于将事件处理程序绑定到命令对象。因此，你创建一个 CommandID 实例来寻址放入“工具”菜单中的命令，然后实例化一个 MenuCommand 对象，将 MenuItemCallback 方法指定为由 CommandID 实例所指定命令的响应。这段简短初始化代码的结果是：当用户在“工具”菜单中单击“简单命令”菜单项时，包通过执行 MenuItemCallback 方法来处理该事件，该方法使用 IVsUIShell 服务从 IDE 内部弹出一个消息框。

如前所述，包是注册到 Visual Studio 的 COM 对象，用于支持按需加载机制，并允许将菜单和工具栏合并到 IDE 的用户界面中。要注册的信息是在生成过程中从分配给包类的特性中创建的：

```
[PackageRegistration(UseManagedResourcesOnly = true)]
[InstalledProductRegistration("#110", "#112", "*1.0", IconResourceID = 400)]
[ProvideMenuResource("Menus.ctmenu", 1)]
[Guid(GuidList.guidSimplePackagePkgString)]
public sealed class SimplePackagePackage : Package
{
    // ...
}
```

表 6-7 总结了 Visual Studio 用于将包集成到 IDE 中的特性的作用。

## 表 6-7：装饰包类的特性

| 特性 | 描述 |
| :--- | :--- |
| PackageRegistration | 将此特性添加到类时，生成过程会将其视为包，并查找其他特性以根据你的意图准备包注册。在此示例中，此特性将 UseManagedResourcesOnly 标志设置为指示包使用的所有资源都在托管包中描述，而不是在附属 DLL 中。 |
| InstalledProductRegistration | 此特性负责提供在 IDE 的“帮助”➤“关于”对话框中显示的信息。此特性的构造函数接受描述保存要显示信息的资源的参数。这些资源在 VSPackage.resx 文件中定义。 |
| ProvideMenuResource | 此特性创建关于包提供的菜单和工具栏项的注册表项。Visual Studio 使用此处的嵌入式资源将包菜单合并到 Visual Studio 菜单中。 |
| Guid | 包是 COM 对象，因此必须具有唯一标识它们的 GUID。.NET 框架使用 Guid 特性将此 GUID 值分配给类型。 |

> 有关许多其他注册特性的更多信息，请查阅 VS SDK 参考文档以获取更多详细信息。

## 命令表

向导生成了一个名为 `SimplePackage.vsct` 的文件。这是一个 XML 文件，文件扩展名源自 Visual Studio 命令表（VSCT）表达式的缩写。XML 文件的架构定义了包拥有的 `command table`。

命令表在生成过程中被转换为二进制格式，并作为资源嵌入到包程序集中。在注册阶段，此资源的 ID 会被写入注册表。当 Visual Studio 启动时，它会加载此二进制资源信息，并将其与 IDE 的菜单（包括工具栏和上下文菜单）合并。为了避免每次启动 Visual Studio 时都进行菜单合并，IDE 使用缓存机制，仅为每个包执行一次合并过程。

清单 6-4 显示了示例包的命令表。为了节省空间，已从该清单中删除了放入生成文件中的所有注释。你应该阅读生成的 `.vsct` 文件中的那些注释，因为它们将帮助你更好地理解命令表的结构。

```
LISTING 6-4: SimplePackage.vsct

<?xml version="1.0" encoding="utf-8"?>
<CommandTable xmlns="http://schemas.microsoft.com/VisualStudio/2005-10-18/CommandTable" xmlns:xs="http://www.w3.org/2001/XMLSchema">
<Extern href="stdidcmd.h"/>
<Extern href="vsshlids.h"/>
<Extern href="msobtnid.h"/>
<Commands package="guidSimplePackagePkg">
<Groups>
<Group guid="guidSimplePackageCmdSet" id="MyMenuGroup" priority="0x0600">
<Parent guid="guidSHLMainMenu" id="IDM_VS_MENU_TOOLS"/>
</Group>
</Groups>
<Buttons>
<Button guid="guidSimplePackageCmdSet" id="cmdidExecuteSimpleCommand"
priority="0x0100" type="Button">
<Parent guid="guidSimplePackageCmdSet" id="MyMenuGroup" />
<Icon guid="imgImages" id="bmpPic1" />
<Strings>
<ButtonText>cmdidExecuteSimpleCommand</ButtonText>
<CommandName>Simple Command</CommandName>
</Strings>
</Button>
</Buttons>
<Bitmaps>
<Bitmap guid="guidImages" href="Resources\\Images_32bit.bmp" />
<usedList>bmpPic1, bmpPic2, bmpPicSearch, bmpPicX, bmpPicArrows</usedList>
</Bitmaps>
</Commands>
```

