

```csharp
// color within the BorderSelectedColor control.
// </summary>
// <param name="color">The current color under
// the mouse cursor.</param>
private void DisplayColor(Color color)
{
    //Set the border color to match
    //the selected color
    SolidColorBrush brush =
        new SolidColorBrush(color);

    BorderSelectedColor.Background = brush;

    //Display the RGB values
    string rgb = color.R.ToString() + ", "
        + color.G.ToString() + ", "
        + color.B.ToString();

    TextBlockRGB.Text = rgb;
}

// <summary>
// Display the VB or C# code to implement the
// provided Color
// </summary>
// <param name="color">The color to implement</param>
// <param name="isVB">True to generate VB; false
// for C#</param>
private void DisplayCode(Color color, bool isVB)
{
    string code = "";

    if (isVB)
    {
        code = "Dim color As Color = ";
    }
    else
    {
        code = "Color color = ";
    }

    code = code + "Color.FromArgb(" +
        color.R.ToString() + ", " +
        color.G.ToString() + ", " +
        color.B.ToString() + ");";

    TextBlockCode.Text = code;
}
```

**提示**
要隔离和测试用户控件，您可能希望将 WPF 项目添加到解决方案中，并在 XAML 窗口中托管该控件进行测试。只需将控件拖放到设计窗口并运行项目。

用户控件就位后，您就可以进入加载项开发的第二阶段：将用户控件接入 IDE。

## 完成包

`package` 类已经包含我们需要的所有基本代码；用户控件/工具窗口 UI 和代码完成后，我们基本上就完成了。如果我们在此阶段运行包，将启动加载了包的 Visual Studio 沙盒副本。我们只需要知道如何触发工具窗口显示。启动代码已经在 `ShowToolWindow` 例程中。

**注意**
在 Visual Studio 术语中，工具窗口只不过是一个可以在 IDE 中停靠或浮动的简单窗口。

自定义工具窗口项目项已经为我们提供了一个显示工具窗口的简单例程。该例程已连接到菜单命令，并已配置为在工具窗口中显示我们的自定义用户控件。作为参考，以下是您将在包类中找到的默认实现。

单击此处查看代码图像

```csharp
/// <summary>
/// This function is called when the user clicks the
/// menu item that shows the tool window. See the
/// Initialize method to see how the menu item is
/// associated to this function using the
/// OleMenuCommandService service and the MenuCommand
/// class.
/// </summary>
private void ShowToolWindow(object sender, EventArgs
e)
{
    //Get the instance number 0 of this tool window.
    //This window is single instance, so this instance
    //is actually the only one.
    //The last flag is set to true so that if the tool
    //window does not exist, it will be created.
    ToolWindowPane window =
    this.FindToolWindow(typeof(MyToolWindow), 0, true);
    if ((null == window) || (null == window.Frame))
    {
        throw new
    NotSupportedException(Resources.CanNotCreateWindow);
}
IVsWindowFrame windowFrame =
    (IVsWindowFrame)window.Frame;
    Microsoft.VisualStudio.ErrorHandler.ThrowOnFailure
}
```

VSCT 文件已为您构建；以下是 .vsct 文件中将显示工具窗口的命令连接到菜单项并将其放入“其他窗口”菜单的片段。

单击此处查看代码图像

```xml
<Button guid="guidColorSelectorCmdSet"
    id="cmdidColorSelectorToolWindow"
    priority="0x0100" type="Button">
    <Parent guid="guidSHLMainMenu"
    id="IDG_VS_WNDO_OTRWNDWS1"/>
    <Icon guid="guidImages" id="bmpPic1" />
    <Strings>
    <ButtonText>Color Selector Tool Window</ButtonText></Strings></Button>
```

如果您检查 Parent 元素，将看到 id 属性设置为 IDG_VS_WNDO_OTRWNDWS1。这是一个引用 Visual Studio 中标准“其他窗口”菜单的常量。每个标准 Visual Studio 菜单都有预定义的 GUID 和 ID。访问 MSDN 并搜索“GUIDs and IDs of Visual Studio Menus”以获取完整参考。

我们的包已完全功能。图 15.10 显示了包 UI 作为 Visual Studio 实例中的工具窗口运行。接下来提供了工具窗口关键组件的清单：清单 15.4 提供工具窗口扩展代码，清单 15.5 和 15.6 分别提供工具窗口控件本身的 XAML 和代码隐藏。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_707_0.png)

图 15.10 ColorSelector 包在 Visual Studio 中运行。

## 清单 15.4 ColorSelectorPackage 类

单击此处查看代码图像

```csharp
using System;
using System.Diagnostics;
using System.Globalization;
using System.Runtime.InteropServices;
using System.ComponentModel.Design;
using Microsoft.Win32;
using Microsoft.VisualStudio;
using Microsoft.VisualStudio.Shell.Interop;
using Microsoft.VisualStudio.OLE.Interop;
using Microsoft.VisualStudio.Shell;

namespace VisualStudioUnleashed.ColorSelector
{
    /// <summary>
    /// This is the class that implements the package
    /// exposed by this
    /// assembly.
    /// The minimum requirement for a class to be
considered a valid package
// for Visual Studio is to implement the
IVsPackage interface and register
itself
// with the shell. This package uses the helper
classes defined in the
// Managed Package Framework (MPF) to do it: it
derives from the
// Package class that provides the implementation
of the IVsPackage
// interface and uses the registration attributes
defined in the
// framework to register itself and its
components with the shell.
// </summary>
//This attribute tells the PkgDef creation utility
(CreatePkgDef.exe)
//that this class is a package.
[PackageRegistration(UseManagedResourcesOnly =
true)]
//This attribute is used to register the
information needed to show
//this package in the Help/About dialog of Visual
Studio.
[InstalledProductRegistration("#110", "#112",
"1.0",
IconResourceID = 400)]
//This attribute is needed to let the shell know
that this package
// exposes some menus.
[ProvideMenuResource("Menus.ctmenu", 1)]
//This attribute registers a tool window exposed
by this package.
[ProvideToolWindow(typeof(MyToolWindow))]
[Guid(GuidList.guidColorSelectorPkgString)]
public sealed class ColorSelectorPackage : Package
{
// <summary>
// Default constructor of the package.
namespace ColorSelectorExtension
{
using System;
using System.Runtime.InteropServices;
using Microsoft.VisualStudio.Shell;
// <summary>
// This class implements the tool window exposed
by this package
// and hosts a user control.
// </summary>
// <remarks>
// In Visual Studio, tool windows are composed of
a frame
// (implemented by the shell) and a pane,
// usually implemented by the package
implementer.
// <para>
// This class derives from the ToolWindowPane
// class provided
// from the MPF in order to use its
// implementation of the IVsUIElementPane
// interface.
// </para>
// </remarks>
    [Guid("a320ef24-e22a-41de-9d6b-7eece4f50e61")]
    public class ColorSelectorToolWindow :
    ToolWindowPane
    {
        /// <summary>
        /// Initializes a new instance of the
        /// <see cref="ColorSelectorToolWindow"/>
        class.
        /// </summary>
        public ColorSelectorToolWindow() : base(null)
        {
            this.Caption = "ColorSelectorToolWindow";
            //Set the image that will appear on the
            tab of the
            //window frame when docked with another
            window.
            //The resource ID corresponds to the one
            //in the resx file, while the Index is the
            //in the bitmap strip. Each image in the
            strip
            //is 16x16.
            this.BitmapResourceID = 301;
            this.BitmapIndex = 1;
            //This is the user control hosted by the
            tool
            //window; note that, even if this class
            implements
            //IDisposable, we are not calling Dispose
            on this object.
            //This is because ToolWindowPane calls
            Dispose on
            //the object returned by the Content
            property.
            this.Content = new
            ColorSelectorToolWindowControl();
        }
    }
}
```

## 清单 15.5 用户控件 XAML

单击此处查看代码图像

```xml
<UserControl
    x:Class="ColorSelectorExtension.ColorSelectorToolWindow
```

