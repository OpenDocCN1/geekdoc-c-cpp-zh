

<Application.Resources>
<ResourceDictionary>
<ResourceDictionary.MergedDictionaries>
<ResourceDictionary Source="/ResourceLib;component/Dictionary1.xaml" />
</ResourceDictionary.MergedDictionaries>
</ResourceDictionary>
</Application.Resources>

现在可以以与本地资源相同的方式使用引用程序集中的资源（代码文件 StylesAndResources/ResourcesDemo.xaml）：

```
<Button Width="300" Height="50" Style="{StaticResource PinkButtonStyle}"
Content="Referenced Resource" />
```

## 触发器

使用触发器，可以根据某些事件或属性值变化动态更改控件的外观和感觉。例如，当用户将鼠标移到按钮上时，按钮可以更改其外观。通常，您需要使用 C# 代码来完成此操作。使用 WPF，您也可以使用 XAML 来完成此操作，只要仅影响 UI 即可。

XAML 中有几种触发器。属性触发器在属性值变化时立即激活。多触发器基于多个属性值。事件触发器在事件发生时触发。数据触发器在绑定的数据发生变化时发生。本节讨论属性触发器、多触发器和数据触发器。事件触发器将在后续动画部分中说明。

### 属性触发器

Style 类具有一个 Triggers 属性，可用于分配属性触发器。以下示例（代码文件 TriggerDemo/PropertyTriggerWindow.xaml）在 Grid 面板中包含一个 Button 元素。使用窗口资源，为 Button 元素定义了默认样式。该样式指定 Background 设置为 LightBlue，FontSize 设置为 17。这是应用程序启动时 Button 元素的样式。使用触发器，控件的样式会发生变化。触发器在 Style.Triggers 元素内定义，使用 Trigger 元素。一个触发器分配给属性 IsMouseOver；另一个触发器分配给属性 IsPressed。这两个属性都在样式适用的 Button 类中定义。如果 IsMouseOver 的值为 true，则触发器触发并将 Foreground 属性设置为 Red，FontSize 属性设置为 22。如果按钮被按下，则属性 IsPressed 为 true，第二个触发器触发并将 TextBox 的 Foreground 属性设置为 Yellow：

> 注意 如果 IsPressed 属性设置为 true，则 IsMouseOver 属性也会为 true。按下按钮还需要鼠标位于按钮上方。按下按钮会触发其触发并相应更改属性。在此，触发器的顺序很重要。如果将 IsPressed 属性触发器移至 IsMouseOver 属性触发器之前，则 IsMouseOver 属性触发器将覆盖第一个触发器设置的值。

```
<Window x:Class="TriggerDemo.PropertyTriggerWindow"
    xmlns="http://schemas.microsoft.com/windowfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="PropertyTriggerWindow" Height="300" Width="300">
  <Window.Resources>
    <Style TargetType="Button">
        <Setter Property="Background" Value="LightBlue" />
        <Setter Property="FontSize" Value="17" />
        <Style.Triggers>
            <Trigger Property="IsMouseOver" Value="True">
                <Setter Property="Foreground" Value="Red" />
                <Setter Property="FontSize" Value="22" />
            </Trigger>
            <Trigger Property="IsPressed" Value="True">
                <Setter Property="Foreground" Value="Yellow" />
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

当触发器的原因不再有效时，无需将属性值重置为原始值。例如，您不需要为 IsMouseOver=true 和 IsMouseOver=false 定义触发器。一旦触发器的原因不再有效，触发器所做的更改会自动重置为原始值。

图 35-20 显示了触发器示例应用程序，在该应用程序中，当按钮获得焦点时，按钮的前景色和字体大小会从其原始值更改。

![](img/9fdff676649c44eb6299d9627f96c2c3_1137_0.png)

> 注意 使用属性触发器时，更改控件外观、字体、颜色、不透明度等非常容易。当鼠标移到其上时，键盘设置焦点——无需编写一行编程代码。

Trigger 类定义了以下属性以指定触发器操作。

| 触发器属性 | 说明 |
|---|---|
| Property Value | 对于属性触发器，Property 和 Value 属性用于指定触发器何时触发——例如，Property="IsMouseOver" Value="True"。 |
| Setters | 触发器触发后，可以使用 Setters 定义一组 Setter 元素以更改属性值。Setter 类定义了用于更改对象属性的 Property、TargetName 和 Value 属性。 |
| EnterActions ExitActions | 与定义 setters 不同，可以定义 EnterActions 和 ExitActions。使用这两个属性，可以定义一组 TriggerAction 元素。EnterActions 在触发器启动时触发（对于属性触发器，即当 Property/Value 组合适用时）；ExitActions 在触发器结束前触发（即当 Property/Value 组合不再适用的那一刻）。可以使用这些操作指定的触发器操作派生自基类 TriggerAction，例如 SoundPlayerAction 和 BeginStoryboard。使用 SoundPlayerAction，可以开始播放声音。BeginStoryboard 用于动画，将在本章后面讨论。 |

### 多触发器

当属性值变化时，属性触发器会触发。如果需要因为两个或多个属性具有特定值而设置触发器，可以使用 MultiTrigger。

MultiTrigger 具有一个 Conditions 属性，可用于指定属性的有效值。它还具有一个 Setters 属性，可用于指定需要设置的属性。在以下示例（代码文件 TriggerDemo/MultiTriggerWindow.xaml）中，为 TextBox 元素定义了一个样式，使得当 IsEnabled 属性为 True 且 Text 属性的值为 Test 时触发器适用。如果两者都适用，则 TextBox 的 Foreground 属性设置为 Red：

```
<Window x:Class="TriggerDemo.MultiTriggerWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MultiTriggerWindow" Height="300" Width="300">
  <Window.Resources>
    <Style TargetType="TextBox">
      <Setter Property="Text">
        <MultiTrigger>
          <MultiTrigger.Conditions>
            <Condition Property="IsEnabled" Value="True" />
            <Condition Property="Text" Value="Test" />
          </MultiTrigger.Conditions>
          <MultiTrigger.Setters>
            <Setter Property="Foreground" Value="Red" />
          </MultiTrigger.Setters>
        </MultiTrigger>
      </Setter>
    </Style>
  </Window.Resources>
  <Grid>
    <TextBox />
  </Grid>
</Window>
```

### 数据触发器

如果绑定到控件的数据满足特定条件，数据触发器就会触发。在以下示例（代码文件 TriggerDemo/Book.cs）中，使用了一个 Book 类，该类根据书籍的出版商具有不同的显示效果。

Book 类定义了 Title 和 Publisher 属性，并对 ToString 方法进行了重载：

```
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

在 XAML 代码中，为 ListBoxItem 元素定义了一个样式。该样式包含绑定到用于项目的类的 Publisher 属性的 DataTrigger 元素。如果 Publisher 属性的值为 Wrox Press，则 Background 设置为 Red。对于出版商 Wiley 和 Apress，Background 分别设置为 Yellow 和 DarkGray（代码文件 TriggerDemo/DataTriggerWindow.xaml）：

