
```
/// in the command table file)
/// </summary>
/// <param name="package">Owner package, not null.</param>
private MyCommand1(Package package)
{
    if (package == null)
    {
        throw new ArgumentNullException("package");
    }

    this.package = package;

    OleMenuCommandService commandService =
        this.ServiceProvider.GetService(
            typeof(IMenuCommandService)) as OleMenuCommandService;
    if (commandService != null)
    {
        CommandID menuCommandID =
            new CommandID(MenuGroup, CommandID);
        EventHandler eventHandler =
            this.ShowMessageBox;
        MenuCommand menuItem =
            new MenuCommand(eventHandler, menuCommandID);
        commandService.AddCommand(menuItem);
    }
}

/// <summary>
/// Gets the instance of the command.
/// </summary>
public static MyCommand1 Instance
{
    get;
    private set;
}

/// <summary>
/// Gets the service provider from the owner package.
/// </summary>
private IServiceProvider ServiceProvider
{
    get
    {
        return this.package;
    }
}

/// <summary>
/// Initializes the singleton instance of the command.
/// </summary>
/// <param name="package">Owner package, not null.</param>
public static void Initialize(Package package)
{
    Instance = new MyCommand1(package);
}

/// <summary>
/// Shows a message box when the menu item is clicked.
/// </summary>
/// <param name="sender">Event sender.</param>
/// <param name="e">Event args.</param>
private void ShowMessageBox(object sender,
    EventArgs e)
{
    //Show a MessageBox to prove we were here
    IVsUIShell uiShell =
        (IVsUIShell)Package.GetGlobalService(t:
Guid clsid = Guid.Empty;
int result;
Microsoft.VisualStudio.ErrorHandler.ThrowOn
    uiShell.ShowMessageBox(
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
        out result));
}
}
```

查看清单 15.2：在构造函数例程中，有一段代码有效地将回调事件链接到我们的命令，从而允许我们在单击命令菜单项时做出响应。

首先，通过 OleMenuCommandService 创建命令处理程序。你可以在 MSDN 上找到有关此对象的更多信息，但它本质上是 shell 扩展用于添加菜单命令处理程序并为这些菜单命令定义“动词”的托管类。让我们来看看代码：

> 单击此处查看代码图像

```
//Add our command handlers for menu
//(commands must exist in the .vsct file)
OleMenuCommandService mcs = GetService(
    typeof(IMenuCommandService)
) as OleMenuCommandService;
```

假设我们已成功获取有效的 OleMenuCommandService 对象，例程随后使用以下代码创建对菜单命令本身的引用：

单击此处查看代码图像

```
//Create the command for the menu item.
CommandID menuCommandID = new CommandID(
    GuidList.guidMyFirstPackageCmdSet,
    (int)PkgCmdIDList.cmdidMyCommand);
```

CommandID 对象使用 GUID 和 ID 创建，这两者共同唯一表示该命令。换句话说，联合使用的 GUID 和 ID 是唯一标识该命令的键；CommandID 对象最好理解为该键的包装器。

要为我们的包定义命令，我们需要修改一个名为 Visual Studio 命令表 (VSCT) 的内容。

## 编辑 VSCT

正如我们之前讨论过的，命令只不过是导致扩展执行某个操作的触发器。VSCT 显示扩展支持的命令列表及其相应定义。如果没有触发命令的方式，命令几乎毫无用处。VSCT 还包含有关命令在 IDE 中如何公开的信息（通常作为菜单项或工具栏按钮）。

从物理上讲，VSCT 实现为带有 .vsct 扩展名的 XML 文件。当你使用包向导生成项目时，此文件会自动创建。清单 15.3 包含完成包向导后为我们生成的命令表 XML。

## 清单 15.3 由包向导生成的 VSCT 文件

单击此处查看代码图像

```
<?xml version="1.0" encoding="utf-8"?>
<CommandTable
    xmlns="http://schemas.microsoft.com/VisualStudio/2005-10-18/CommandTable"
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
<!---This is the file that defines the actual layout and type of the commands. It is divided in different sections (e.g. command definition, command placement, ...), with each defining a specific set of properties. See the comment before each section for more details about how to use it. -->

<!---The VSCT compiler (the tool that translates this file into the binary format that Visual Studio will consume) has the ability to run a preprocessor on the vsct file; this preprocessor is (usually) the C++ preprocessor, so it is possible to define includes and macros with the same syntax used in C++ files. Using this ability of the compiler here, we include files defining some of the constants that we will use inside the file. -->

<!--This is the file that defines the IDs for all the commands exposed by Visual Studio. -->
<Extern href="stdidcmd.h"/>

<!--This header contains the command ids for the menus provided by the shell. -->
<Extern href="vsshlids.h"/>

<!--The Commands section is where the commands, menus, and menu groups are defined. This section uses a Guid to identify the package that provides the command defined inside it. -->
<Commands package="guidMyFirstPackagePkg">

<!--Inside this section we have different subsections: one for the menus, another for the menu groups, one for the buttons (the actual commands), one for the combos, and the last one for the bitmaps used. Each element is identified by a command id that is a unique pair of guid and numeric identifier; the guid part of the identifier is usually called "command set" and is used to group different commands inside a logically related group; your package should define its own command set in order to avoid collisions with command ids defined by other packages. -->

<!--In this section you can define new menu groups. A menu group is a container for other menus or buttons (commands); from a visual point of view you can see the group as the part of a menu contained between two lines. The parent of a group must be a menu. -->
<Groups>
<Group guid="guidMyFirstPackageCmdSet" id="MyMenuGroup" priority="0x0600">
<Parent guid="guidSHLMainMenu" id="IDM_VS_MENU_TOOLS"/>
</Group>
</Groups>

<!--Buttons section. -->
<!--This section defines the elements the user can interact with, like a menu command or a button or a combo box in a toolbar. -->
<Buttons>
<!--To define a menu group you have to specify its ID, the menu, and its display priority. The command is visible and enabled by default. If you need to change the visibility, status, etc., you can use the CommandFlag node. You can add more than one CommandFlag node e.g.:
<CommandFlag>DefaultInvisible</CommandFlag>
<CommandFlag>DynamicVisibility</CommandFlag>
If you do not want an image next to your command, remove the Icon node / -->
<Button guid="guidMyFirstPackageCmdSet" id="cmdidMyCommand" priority="0x0100" type="Button">
<Parent guid="guidMyFirstPackageCmdSet" id="MyMenuGroup" />
<Icon guid="guidImages" id="bmpPic1" />
<Strings>
<ButtonText>My First Package Command</ButtonText>
</Strings>
</Button>
</Buttons>

<!--The bitmaps section is used to define the bitmaps that are used for the commands.-->
<Bitmaps>
<!---The bitmap id is defined in a way that is a little bit different from the others: the declaration starts with a guid for the bitmap strip, then there is the resource id of the bitmap strip containing the bitmaps and then there are the numeric ids of the elements used inside a button definition. An important aspect of this declaration is that the element id must be the actual index (1-based) of the bitmap inside the bitmap strip. -->
<Bitmap guid="guidImages" href="Resources\Images.png" usedList="bmpPic1, bmpPic2, bmpPicSearch, bmpPicX, bmpPicArrows"/>
</Bitmaps>
</Commands>

<Symbols>
<!---This is the package guid. -->
<GuidSymbol name="guidMyFirstPackagePkg" value="{4f99e1af-b906-4e30-a40a-26f217a6b9ab}" />
<!---This is the guid used to group the menu commands together -->
<GuidSymbol name="guidMyFirstPackageCmdSet" value="{25e4d809-1d51-4bc4-b35c-d54e82d71907}">
<IDSymbol name="MyMenuGroup" value="0x1020" />
<IDSymbol name="cmdidMyCommand" value="0x0100" />
</GuidSymbol>

<GuidSymbol name="guidImages" value="{e1e9e76f-29b9-43b0-b2e2-80d7cdea6bc3}">
<IDSymbol name="bmpPic1" value="1" />
<IDSymbol name="bmpPic2" value="2" />
<IDSymbol name="bmpPicSearch" value="3" />
<IDSymbol name="bmpPicX" value="4" />
<IDSymbol name="bmpPicArrows" value="5" />
<IDSymbol name="bmpPicStrikethrough" value="6" />
</GuidSymbol>
</Symbols>
```
