

```xml
<Setter Property="Button.FontFamily" Value="Comic Sans MS"/>
</Style>
<Window.Resources>
<Grid>
<Button Style="{StaticResource buttonStyle}" Panel.ZIndex="1"
Content="Button" Margin="169,84,34,0" Name="button1" Height="23"
VerticalAlignment="Top" />
<Button Style="{StaticResource buttonStyle}" Panel.ZIndex="1"
Content="Button" Height="23" Margin="0,0,0,0" Name="button2"
Width="76" />
<Image Panel.ZIndex="0" Margin="0,0,0,0" Name="image1">
<Image.Source>
<BitmapImage UriSource="Bell.gif" />
</Image.Source>
</Image>
</Grid>
</Window>
```

两个按钮现在都在设计视图窗口中使用相同的样式显示。

你刚刚输入的代码使用 StaticResource 关键字而非 DynamicResource 关键字来引用按钮样式。静态资源的作用域规则与 C# 类似，要求你在引用资源之前先定义它。在本练习的步骤 1 中，你在定义该样式的 XAML 代码上方引用了 buttonStyle 样式，因此该样式名称实际上不在作用域内。这种超出作用域的引用之所以有效，是因为使用 DynamicResource 会将资源引用的解析时间推迟到运行时，到那时资源应该已经被创建。

一般来说，静态资源比动态资源更高效，因为它们在应用程序构建时就被解析，但动态资源提供了更大的灵活性。例如，如果资源本身在应用程序执行过程中发生变化（你可以编写代码在运行时更改样式），则任何使用 StaticResource 引用该样式的控件都不会被更新，但任何使用 DynamicResource 引用该样式的控件都会被更新。

> 注意 静态资源和动态资源的行为存在许多其他差异，以及何时可以动态引用资源的限制。有关更多信息，请参阅 Visual Studio 2010 附带的 .NET Framework 文档。

样式定义中仍存在少量重复；每个属性（背景、前景和字体系列）都明确声明它们是按钮属性。你可以通过在 Style 标记中指定 TargetType 属性来删除这种重复。

- 4. 修改样式定义以指定 `TargetType` 属性，并从每个属性中删除 `Button` 引用，如下所示：

```xml
<Style x:Key="buttonStyle" TargetType="Button">
    <Setter Property="Background" Value="Gray"/>
    <Setter Property="Foreground" Value="white"/>
    <Setter Property="FontFamily" Value="Comic Sans MS"/>
</Style>
```

你可以向窗体添加任意数量的按钮，并使用 `buttonStyle` 样式对它们全部进行样式设置。但是其他控件（如标签和文本框）呢？

- 5. 在设计视图窗口中，单击 MainWindow 窗体，然后单击工具箱选项卡。在常用部分，单击 TextBox，然后在窗体下半部分的任意位置单击。

TextBox 控件已添加到窗体。

- 6. 在 XAML 窗格中，更改文本框控件的定义，并指定以下示例中以粗体显示的 Style 属性，尝试应用 buttonStyle 样式：

```xml
<TextBox Style="{StaticResource buttonStyle}" Height="21"
    Margin="114,0,44,58" Name="textBox1" VerticalAlignment="Bottom" />
```

毫不奇怪，尝试将文本框的样式设置为用于按钮的样式会失败。XAML 窗格在 TextBox 控件中对样式的引用下方显示蓝色下划线。如果将鼠标悬停在该元素上，将出现一个工具提示并显示消息 "Button" TargetType does not match type of element "TextBox"。如果尝试生成应用程序，将显示相同的错误消息并失败。

- 7. 要修复此错误，在 XAML 窗格中，将样式定义中的 TargetType 更改为 Control，并将 Key 属性更改为 bellRingersStyle（一个更有意义的名称），然后按此处以粗体显示的方式修改按钮和文本框控件中对样式的引用：

```xml
<Window x:Class="BellRingers.MainWindow"
    ...
    <Window.Resources>
        <Style x:Key="bellRingersStyle" TargetType="Control">
            <Setter Property="Background" Value="Gray"/>
            <Setter Property="Foreground" Value="white"/>
            <Setter Property="FontFamily" Value="Comic Sans MS"/>
        </Style>
    </Window.Resources>
    <Grid>
        <Button Style="{StaticResource bellRingersStyle}" ... />
        ...
        <Button Style="{StaticResource bellRingersStyle}" ... />
        ...
        <TextBox ... Style="{StaticResource bellRingersStyle}" ... />
    </Grid>
</Window>
```

将样式的 TargetType 属性设置为 Control 指定该样式可以应用于任何从 Control 类继承的控件。在 WPF 模型中，许多不同类型的控件（包括文本框和按钮）都继承自 Control 类。但是，你只能为明确属于 Control 类的属性提供 Setter 元素。（按钮有一些不属于 Control 类的其他属性；如果你指定任何这些仅限按钮的属性，则无法将 TargetType 设置为 Control。）

- 8. 在调试菜单上，单击不启动调试以生成并运行应用程序。在文本框中键入一些文本，并验证它是否使用 Comic Sans MS 字体以白色显示。

不幸的是，所选颜色使得在单击文本框并键入文本时，文本插入符稍微难以看清。你将在后续步骤中修复此问题。

- 9. 关闭窗体，然后返回到 Visual Studio 2010。

- 10. 在 XAML 窗格中，编辑 bellRingersStyle 样式并添加以下代码中以粗体显示的 <Style.Triggers> 元素。（如果收到 TriggerCollection 已密封的错误消息，只需重新生成解决方案。）

```xml
<Style x:Key="bellRingersStyle" TargetType="Control">
    <Setter Property="Background" Value="Gray"/>
    <Setter Property="Foreground" Value="White"/>
    <Setter Property="FontFamily" Value="Comic Sans MS"/>
    <Style.Triggers>
        <Trigger Property="IsMouseOver" Value="True">
            <Setter Property="Background" Value="Blue" />
        </Trigger>
    </Style.Triggers>
</Style>
```

触发器指定在属性值更改时要执行的操作。bellRingersStyle 样式检测 IsMouseOver 属性的变化，以暂时修改鼠标悬停控件的背景颜色。

![](img/d9ef2aad03011fc9c19e1bfdac39751d_486_0.png)

> **注意** 不要将触发器与事件混淆。触发器响应属性值的暂时性变化。当触发属性的值恢复到其原始值时，触发的操作将被撤销。在先前所示的示例中，当控件的 IsMouseOver 属性不再为 true 时，Background 属性将设置回其原始值。事件指定在应用程序中发生重大事件（例如用户单击按钮）时要执行的操作；事件执行的操作在事件结束时不会被撤销。

- 11. 在调试菜单上，单击不启动调试以再次生成并运行应用程序。这次，当你将鼠标移到文本框上方时，它会变为蓝色，以便你更轻松地看到文本插入符。当你将鼠标移开时，文本框会恢复为原始灰色。请注意，按钮的行为并不完全相同。按钮控件已经实现了此功能，当你将鼠标悬停在其上方时，它们会变为较浅的蓝色。这种默认行为会替代样式中指定的触发器。

- 12. 关闭窗体，然后返回到 Visual Studio 2010。

> 注意 你可以使用的一种替代方法是，在窗体上全局应用字体，即设置承载控件的窗口的文本属性。这些属性包括 FontFamily、FontSize 和 FontWeight。但是，样式提供了其他设施，例如触发器，并且你不限于设置与字体相关的属性。如果你为窗口指定文本属性并将样式应用于窗口中的控件，则控件的样式优先于窗口的文本属性。

## WPF 应用程序的运行方式

WPF 应用程序可以包含任意数量的窗体——你可以通过使用 Visual Studio 2010 中“项目”菜单上的“添加窗口”命令向应用程序添加窗体。应用程序如何知道在启动时显示哪个窗体？如果你还记得第 1 章的内容，这就是 App.xaml 文件的用途。如果你打开 BellRingers 项目的 App.xaml 文件，你会发现它如下所示：

```xml
<Application x:Class="BellRingers.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    StartupUri="MainWindow.xaml">
    <Application.Resources>
    </Application.Resources>
</Application>
```

生成 WPF 应用程序时，编译器将此 XAML 定义转换为 Application 对象。Application 对象控制应用程序的生存期，并负责创建应用程序显示的初始窗体。你可以将 Application 对象视为为应用程序提供 Main 方法。关键属性是 StartupUri，它指定 Application 对象应创建的窗口的 XAML 文件。生成应用程序时，此属性将转换为创建并打开指定 WPF 窗体的代码。如果你想显示不同的窗体，只需更改 StartupUri 属性的值即可。

重要的是要意识到，StartupUri 属性指的是 XAML 文件的名称，而不是该 XAML 文件中实现窗口的类。如果你将类从默认名称（MainWindow）重命名，文件名不会更改。（它仍然是 MainWindow.xaml。）同样，如果你更改文件名，该文件中定义的窗口类名称也不会更改。如果窗口类和 XAML 文件的名称不同，可能会产生混淆，因此如果你确实想要重命名，请保持一致，同时更改文件名和窗口类名称。

