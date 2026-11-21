

## 审查 OnConnection 方法

如前所述，Connect 类实现了各种接口方法，以便 VS 可以调用这些方法来运行你的加载项。主要方法之一是 OnConnection，它是 IDTExtensibility2 接口的成员。当加载项加载时，VS 会调用 OnConnection。在调用 OnConnection 时，VS 会传递四个参数，你可以使用这些参数来初始化加载项。本章前一节介绍过的加载项项目向导会生成大量框架代码，这些代码使用 OnConnection 中的参数值来初始化加载项。虽然本章中的示例未修改 OnConnection 方法，但理解该代码有助于了解加载项的初始化方式，以及它如何影响你稍后将编写的代码。我们将先再次查看 OnConnection 参数，然后检查生成的代码。

## 了解 OnConnection 参数

OnConnection 方法有四个参数。每个参数都由 VS 传递给 OnConnection 方法：这些参数提供了初始化加载项所需的所有信息。表 13-3 列出了每个参数及其用途。

| 成员 | 类型 | 用途 |
| :--- | :--- | :--- |
| application | 编译时类型为 Object，但运行时类型由你所使用的版本定义。例如，在旧版 VS 中，Application 的运行时类型是 DTE，但在 VS 2010 中，Application 的运行时类型是 DTE2。 | Application 是整个 VS 应用程序模型的父对象。你使用它来访问 IDE 中的所有窗口、命令和其他部分。 |
| connectMode | ext_ConnectMode 类型的枚举 | 读取此参数以了解加载项的加载时间和方式。在后续章节中，你将看到 OnConnection 方法如何读取此值以确定加载项首次加载的时间。 |
| addInInst | 编译时类型为 Object，但运行时类型是 AddIn。 | 这指的是加载项本身，允许你检查加载项的各种属性。 |
| custom | 数组 | custom 参数在当前示例中未使用，但请考虑我们正在实现一个接口这一事实。除了 VS 2010 之外，你还可以拥有另一个支持实现 IDTExtensibility2 接口的加载项的应用程序（宿主）。这些宿主可以使用 custom 数组参数来传递特定于该应用程序的信息。因此，custom 是另一个可扩展性点，用于使 IDTExtensibility2 接口更加灵活。 |

## 审查 OnConnection 生成的代码

你知道 OnConnection 方法的目的是帮助初始化加载项，并且你已经了解了 VS 填充的参数以及每个参数的含义。清单 13-2 显示了加载项项目向导完成后 VS 生成的代码。它反映了选择命令栏 UI 的结果，如图 13-5 所示。为了更专注于代码本身，已省略代码注释。

### 清单 13-2 OnConnection 方法

```csharp
public void OnConnection(
    object application, ext_ConnectMode connectMode,
    object addInInst, ref Array custom)
{
    _applicationObject = (DTE2)application;
    _addInInstance = (AddIn)addInInst;
    if (connectMode == ext_ConnectMode.ext_cm_UISetup)
    {
        object[] contextGUIDS = new object[] { };
        Commands2 commands = (Commands2)_applicationObject.Commands;
        string toolsMenuName = "Tools";
        Microsoft.VisualStudio.CommandBars.CommandBar
        menuBarCommandBar = ((Microsoft.VisualStudio.CommandBars.CommandBars)
        _applicationObject.CommandBars)["MenuBar"];
        CommandBarControl toolsControl =
        menuBarCommandBar.Controls[toolsMenuName];
        CommandBarPopup toolsPopup =
        (CommandBarPopup)toolsControl;
    }
    Command command = commands.AddNamedCommand2(
    _addInInstance, "KeystrokeFinder",
    "KeystrokeFinder",
    "Executes the command for KeystrokeFinder",
    true, 59, ref contextGUIDS,
    (int)vsCommandStatus.vsCommandStatusSupported +
    (int)vsCommandStatus.vsCommandStatusEnabled,
    (int)vsCommandStyle.vsCommandStylePictAndText,
    vsCommandControlType.vsCommandControlTypeButton);

    if ((command != null) &&
        (toolsPopup != null))
    {
        command.AddControl(
            toolsPopup.CommandBar, 1);
    }
}
catch (System.ArgumentException)
{
}
}
}
```

```vb
Public Sub OnConnection(
    ByVal application As Object,
    ByVal connectMode As ext_ConnectMode,
    ByVal addInInst As Object,
    ByRef custom As Array) Implements IDTExtensibility2.OnConnection
    _applicationObject = CType(application, DTE2)
    _addInInstance = CType(addInInst, AddIn)

    If connectMode = ext_ConnectMode.ext_cm_UISetup Then

        Dim commands As Commands2 =
            CType(_applicationObject.Commands, Commands2)
        Dim toolsMenuName As String = "Tools"

        Dim commandBars As CommandBars =
            CType(_applicationObject.CommandBars, CommandBars)
        Dim menuBarCommandBar As CommandBar =
            commandBars.Item("MenuBar")

        Dim toolsControl As CommandBarControl =
            menuBarCommandBar.Controls.Item(toolsMenuName)
        Dim toolsPopup As CommandBarPopup =
            CType(toolsControl, CommandBarPopup)

        Try

            Dim command As Command =
                commands.AddNamedCommand2(
                    _addInInstance, "KeystrokeFinderVB",
                    "KeystrokeFinderVB",
                    "Executes the command for KeystrokeFinderVB",
                    True, 59, Nothing,
                    CType(vsCommandStatus.vsCommandStatusSupported,
                    Integer) +
                    CType(vsCommandStatus.vsCommandStatusEnabled,
                    Integer),
                    vsCommandStyle.vsCommandStylePictAndText,
                    vsCommandControlType.vsCommandControlTypeButton)
            command.AddControl(toolsPopup.CommandBar, 1)
        Catch argumentException As System.ArgumentException
        End Try
    End If
End Sub
```

将清单 13-2 分解为其组成部分，可以展示 OnConnection 的作用及其对后续代码的影响。方法的第一部分获取几个重要对象的引用：application 和 addInInst。以下摘录展示了如何获取这些对象的引用，并分别将其转换为 DTE2 和 AddIn。对 _applicationObject 和 _addInInstance 的引用是 Connect 类的字段，这一点很重要，因为现在该类的其他方法将能够访问这些对象。

```csharp
_applicationObject = (DTE2)application;
_addInInstance = (AddIn)addInInst;
```

```vb
_applicationObject = CType(application, DTE2)
_addInInstance = CType(addInInst, AddIn)
```

OnConnection 中的其余代码会在“工具”菜单下设置菜单项，如选择构建命令 UI 所示（如图 13-5 所示）。但是，这只发生一次——即应用程序首次运行时。为了确保菜单项只设置一次，代码会检查 connectMode 参数是否设置为 ext_ConnectMode.ext_cm_UISetup，如以下代码所示。OnConnection 方法中的其余代码仅在以下条件为真时才会执行：

```csharp
if (connectMode == ext_ConnectMode.ext_cm_UISetup)
```

```vb
If connectMode = ext_ConnectMode.ext_cm_UISetup Then
```

代码首次运行时，前面 if 语句中的代码将执行，在“工具”菜单中为 KeystrokeFinder 加载项创建一个菜单项。本节后续的代码示例均包含在前面的 if 语句中；了解这一点很有帮助，因为它向你展示了如何在 VS 对象模型中导航以找到所需内容。

以下代码使用 _applicationObject 获取命令列表，即你可以在 VS 中执行的所有操作的列表。如前所述，_applicationObject 的类型是 DTE2，并充当访问 VS 中所有功能的父对象。

```csharp
Commands2 commands =
(Commands2)_applicationObject.Commands;
```

```vb
Dim commands As Commands2 =
CType(_applicationObject.Commands, Commands2)
```

在 VS 自动化对象模型中，菜单项称为 CommandBar。因此，你再次通过 _applicationObject 获取 CommandBars 集合的引用，以引用主 VS 菜单 MenuBar，并将其分配给 menuBarCommandBar。

```csharp
Microsoft.VisualStudio.CommandBars.CommandBar
menuBarCommandBar = (
Microsoft.VisualStudio.CommandBars.CommandBars)
_applicationObject.CommandBars["MenuBar"];
```

```vb
Dim commandBars As CommandBars =
CType(_applicationObject.CommandBars, CommandBars)
Dim menuBarCommandBar As CommandBar =
commandBars.Item("MenuBar")
```

