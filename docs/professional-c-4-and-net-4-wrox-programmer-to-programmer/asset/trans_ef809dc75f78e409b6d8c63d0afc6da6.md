
used. 包 URI 可以指定为 *绝对*，其中 URI 以 `pack://` 开头，也可以指定为 *相对*，如本示例中所用。使用相对语法时，引用的程序集 `ResourceLib`（包含词典）首先位于 `/` 之后，后跟 `component`。Component 表示词典作为资源包含在程序集中。之后，添加词典文件 `Dictionary1.xaml` 的名称。如果词典添加到子文件夹中，还必须声明文件夹名称：

```xml
<Application x:Class="StylesAndResources.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    StartupUri="Window1.xaml">
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="/ResourceLib;component/Dictionary1.xaml" />
            <ResourceDictionary Source="/ResourceLib;component/MergeDictionaries">
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
</Application>
```

代码片段 StylesAndResources/App.xaml

现在可以以与本地资源相同的方式使用引用程序集中的资源：

```xml
<Button Width="300" Height="50" Style="{StaticResource PinkButtonStyle}"
    Content="Referenced Resource" />
```

代码片段 StylesAndResources/ResourceDemo.xaml

## 触发器

使用触发器，您可以根据某些事件或属性值的变化动态更改控件的外观和感觉。例如，当用户将鼠标移到按钮上时，按钮可以更改其外观。通常，您需要使用 C# 代码来完成此操作。使用 WPF，您也可以使用 XAML 来完成此操作，只要仅影响 UI 即可。

XAML 中有几种触发器。属性触发器在属性值更改时立即激活。多触发器基于多个属性值。事件触发器在发生事件时触发。数据触发器在绑定的数据更改时发生。在本节中，将讨论属性触发器、多触发器和数据触发器。事件触发器将在动画部分稍后解释。

### 属性触发器

`Style` 类具有一个 `Triggers` 属性，您可以在其中分配属性触发器。以下示例在 `Grid` 面板中包含一个 `Button` 元素。使用 `Window` 资源，为 `Button` 元素定义了默认样式。该样式指定背景设置为 `LightBlue`，`FontSize` 设置为 17。这是应用程序启动时按钮元素的样式。使用触发器，控件的样式会发生变化。触发器在 `Style.Trigger` 元素中定义，使用 `Trigger` 元素。一个触发器分配给属性 `IsMouseOver`，另一个触发器分配给属性 `IsPressed`。这两个属性都定义在样式应用到的 `Button` 类上。如果 `IsMouseOver` 的值为 `true`，则触发器触发并将 `Foreground` 属性设置为 `Red`，将 `FontSize` 属性设置为 22。如果按下了 `Button`，则属性 `IsPressed` 为 true，第二个触发器触发并将 `TextBox` 的 `Foreground` 属性设置为 `Yellow`。

> 如果 `IsPressed` 属性设置为 true，则 `IsMouseOver` 属性也将为 true。按下按钮还要求鼠标位于按钮上方。按下按钮会触发其触发并相应更改属性。这里触发器的顺序很重要。如果将 `IsPressed` 属性移至 `IsMouseOver` 属性触发器之前，则 `IsMouseOver` 属性触发器将覆盖第一个触发器设置的值。

```xml
<Window x:Class="TriggerDemo.PropertyTriggerWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="PropertyTriggers" Height="300" Width="300">
<Window.Resources>
    <Style TargetType="Button">
        <Setter Property="Background" Value="LightSlate" />
        <Setter Property="FontSize" Value="17" />
        <Style.Triggers>
            <Trigger Property="IsMouseOver" Value="True">
                <Setter Property="Foreground" Value="Red" />
                <Setter Property="FontSize" Value="22" />
            </Trigger>
            <Trigger Property="IsPressed" Value="True">
                <Setter Property="Foreground" Value="Yellow" />
            </Trigger>
            <Trigger Property="IsPressed" Value="False">
                <Setter Property="FontSize" Value="22" />
            </Trigger>
        </Style.Triggers>
    </Style>
</Window.Resources>
<Grid>
    <Button Width="200" Height="30" Content="Click me!" />
</Grid>
</Window>
```

代码片段 TriggerDemo/PropertyTriggerWindow.xaml

当触发原因不再有效时，无需将属性值重置为原始值。例如，无需为 IsMouseOver=true 和 IsMouseOver=false 定义触发器。一旦触发原因不再有效，触发操作所做的更改将自动重置为原始值。

![](img/70ec1e507fa16a933b9a183760a019c9_1070_0.png)

图 35-20 显示了触发器示例应用程序，在鼠标聚焦时，按钮的前景色和字体大小会从其原始值更改。

> 使用属性触发器时，更改控件的外观、字体、颜色、不透明度等非常容易。当鼠标移到其上时，键盘设置焦点——无需编写一行编程代码。

`Trigger` 类定义了以下属性来指定触发操作。

| 触发器属性 | 描述 |
| :--- | :--- |
| Property | 对于属性触发器，Property 和 Value 属性用于指定触发器何时触发，例如，Property="IsMouseOver" Value="True"。 |
| Value | |
| Setters | 触发器触发后，可以使用 Setters 定义一组 Setter 元素以更改属性值。Setter 类定义了 Property、TargetName 和 Value 属性，用于更改对象属性。 |
| EnterActions | 而不是定义 setters，可以定义 EnterActions 和 ExitActions。使用这两个属性，可以定义一组 TriggerAction 元素。EnterActions 在触发器启动时触发（对于属性触发器，即当 Property/Value 组合适用时）；ExitActions 在其结束前触发（即在 Property/Value 组合不再适用的那一刻）。可以使用这些操作指定的触发操作派生自基类 TriggerAction，例如 SoundPlayerAction 和 BeginStoryboard。使用 SoundPlayerAction，可以开始播放声音。BeginStoryboard 用于动画，将在本章后面介绍。 |
| ExitActions | |

### 多触发器

当属性值更改时，属性触发器会触发。如果需要因为两个或多个属性具有特定值而设置触发器，可以使用 MultiTrigger。

MultiTrigger 具有一个 Conditions 属性，用于指定属性的有效值。它还具有一个 Setters 属性，用于指定需要设置的属性。在示例中，为 TextBox 元素定义了一个样式，当 IsEnabled 属性为 True 且 Text 属性的值为 Test 时，触发器适用。如果两者都适用，则 TextBox 的 Foreground 属性设置为 Red：

```xml
<Window x:Class="TriggerDemo.MultiTriggerWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MultiTriggerWindow" Height="300" Width="300">
    <Window.Resources>
        <Style TargetType="TextBox">
            <Style.Triggers>
                <MultiTrigger>
                    <MultiTrigger.Conditions>
                        <Condition Property="IsEnabled" Value="True" />
                        <Condition Property="Text" Value="Test" />
                    </MultiTrigger.Conditions>
                    <MultiTrigger.Setters>
                        <Setter Property="Foreground" Value="Red" />
                    </MultiTrigger.Setters>
                </MultiTrigger>
            </Style.Triggers>
        </Style>
    </Window.Resources>
    <Grid>
        <TextBox />
    </Grid>
</Window>
```

代码片段 TriggerDemo/MultiTriggerWindow.xaml

### 数据触发器

当绑定到控件的数据满足特定条件时，数据触发器会触发。在以下示例中，使用了一个 Book 类，其显示方式因书籍的出版商而异。

Book 类定义了 Title 和 Publisher 属性，并对 ToString() 方法进行了重载：

```csharp
public class Book
{
    public string Title { get; set; }
    public string Publisher { get; set; }

    public override string ToString()
    {
        return Title;
    }
}
```

代码片段 TriggerDemo/Book.cs

在 XAML 代码中，为 ListBoxItem 元素定义了一个样式。该样式包含绑定到用于项目的类的 Publisher 属性的 DataTrigger 元素。如果 Publisher 属性的值为 Wrox Press，则 Background 设置为 Red。对于出版商 Dummies 和 Sybex，Background 分别设置为 Yellow 和 LightBlue：
