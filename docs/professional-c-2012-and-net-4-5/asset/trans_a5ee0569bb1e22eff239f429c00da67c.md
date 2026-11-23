

## 附加属性

与特定类型可用的依赖属性不同，使用附加属性可以为其他类型定义属性。某些容器控件为其子元素定义附加属性；例如，如果使用 DockPanel 控件，则其子元素可用 Dock 属性。Grid 控件定义 Row 和 Column 属性。

以下代码片段演示了在 XAML 中的表现形式。Button 类没有 Dock 属性，但它是从 DockPanel 附加的：

```xml
<DockPanel>
    <Button Content="Top" DockPanel.Dock="Top" Background="Yellow" />
    <Button Content="Left" DockPanel.Dock="Left" Background="Blue" />
</DockPanel>
```

附加属性的定义与依赖属性非常相似，如下一个示例所示。定义附加属性的类必须从基类 DependencyObject 派生，并定义一个普通属性，其中 get 和 set 访问器调用基类的 GetValue 和 SetValue 方法。相似之处到此结束。不再是使用 DependencyProperty 属性调用 Register 方法，而是调用 RegisterAttached，它注册一个现在可用于每个元素的附加属性（代码文件 AttachedPropertyTypeDemo/MyAttachedPropertyProvider.cs）：

```csharp
using System.Windows;
namespace Wrox.ProCSharp.XAML
{
   class MyAttachedPropertyProvider : DependencyObject
   {
      public int MyProperty
      {
         get { return (int)GetValue(MyPropertyProperty); }
         set { SetValue(MyPropertyProperty, value); }
      }
      public static readonly DependencyProperty MyPropertyProperty =
         DependencyProperty.RegisterAttached("MyProperty", typeof(int),
         typeof(MyAttachedPropertyProvider));
      public static void SetMyProperty(UIElement element, int value)
      {
         element.SetValue(MyPropertyProperty, value);
      }
      public static int GetMyProperty(UIElement element)
      {
         return (int)element.GetValue(MyPropertyProperty);
      }
   }
}
```

> **注意** 你可能会认为 DockPanel.Dock 只能添加到 DockPanel 内的元素。实际上，附加属性可以添加到任何元素。但是，没有人会使用此属性值。DockPanel 知道此属性，并从其子元素读取它以进行排列。

在 XAML 代码中，附加属性现在可以附加到任何元素。名为 button2 的第二个 Button 控件附加了属性 MyAttachedPropertyProvider.MyProperty 并赋值为 5（XAML 文件 AttachedPropertyDemo/MainWindow.xaml）：

```xml
<Window x:Class="Wrox.ProCSharp.XAML.MainWindow"
   xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
   xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
   xmlns:local="clr-namespace:Wrox.ProCSharp.XAML"
   Height="350" Width="525">
<Grid x:Name="grid1">
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="*" />
</Grid.RowDefinitions>
<Button Grid.Row="0" x:Name="button1" Content="Button 1" />
<Button Grid.Row="1" x:Name="button2" Content="Button 2" local:MyAttachedPropertyProvider.MyProperty="5" />
<ListBox Grid.Row="2" x:Name="list1" />
</Grid>
</Window>
```

在代码隐藏中执行相同操作时，需要调用类 MyAttachedPropertyProvider 的静态方法 SetMyProperty。不可能通过属性扩展 Button 类。SetProperty 方法需要一个 UIElement 实例，该实例应由属性和值扩展。在以下代码片段中，属性附加到 button1 并将值设置为 44。

属性设置后的 foreach 循环从元素 grid 的所有子元素中检索附加属性的值。值使用类 MyAttachedPropertyProvider 的 GetProperty 方法检索。这是从 DockPanel 和 grid 控件执行的，以便从其子元素检索设置以进行排列（代码文件 AttachedPropertyDemo/MainWindow.xaml.cs）：

```csharp
using System;
using System.Windows;
namespace Wrox.ProCSharp.XAML
{
   public partial class MainWindow : Window
   {
      public MainWindow()
      {
         InitializeComponent();
         MyAttachedPropertyProvider.SetMyProperty(button1, 44);
         foreach (object item in LogicalTreeHelper.GetChildren(grid1))
         {
            FrameworkElement e = item as FrameworkElement;
            if (e != null)
            {
               list1.Items.Add(String.Format("{0}: {1}", e.Name,
               MyAttachedPropertyProvider.GetProperty(e)));
            }
         }
      }
   }
}
```

> 注意 稍后有可用于扩展类的机制。扩展方法可用于用方法扩展任何类。扩展方法仅支持用方法扩展类，不支持属性。它们在第 3 章“对象和类型”中解释。ExpandoObject 类允许用方法和属性扩展类型。要使用此功能，类必须从 ExpandoObject 派生 - ExpandoObject；动态类型在第 12 章“动态语言扩展”中解释。

> 注意 第 35 章“核心 WPF”和第 36 章“使用 WPF 的业务应用程序”展示了许多不同的附加属性的实际应用——例如，来自 Canvas、DockPanel、Grid 等容器控件的附加属性，以及 Validation 类的 ErrorTemplate 属性。

## 标记扩展

使用标记扩展可以使用元素语法或属性语法扩展 XAML。如果 XML 属性包含花括号，则这是标记扩展的标志。通常，带有属性的标记扩展用作简写符号，而不是使用元素。

这样的标记扩展的一个示例是 StaticResourceExtension，它用于查找资源。以下是带有键 gradientBrush1 的线性渐变画笔资源（XAML 文件 MarkupExtensionDemo/MainWindow.xaml）：

```xml
<Window.Resources>
    <LinearGradientBrush x:Key="gradientBrush1" StartPoint="0.5, 0.0" EndPoint="0.5, 1.0">
        <GradientStop Offset="0" Color="Yellow" />
        <GradientStop Offset="0.3" Color="Orange" />
        <GradientStop Offset="0.7" Color="Red" />
        <GradientStop Offset="1" Color="DarkRed" />
    </LinearGradientBrush>
</Window.Resources>
```

可以使用带有属性语法的 StaticResourceExtension 引用此资源以设置 TextBlock 的 Background。属性语法由花括号和不带 Extension 后缀的扩展类名称定义：

```xml
<TextBlock Text="Test" Background="{StaticResource gradientBrush1}" />
```

属性简写符号的较长形式使用元素语法，如下一个代码片段所示。StaticResourceExtension 定义为 TextBlock.Background 元素的子元素。属性 ResourceKey 通过属性设置为 gradientBrush1。在前一个示例中，资源键不是通过属性 ResourceKey 设置的（这也是可能的），而是通过可以设置资源键的构造函数重载：

```xml
<TextBlock Text="Test">
    <TextBlock.Background>
        <StaticResourceExtension ResourceKey="gradientBrush1" />
    </TextBlock.Background>
</TextBlock>
```

### 创建自定义标记扩展

标记扩展是通过定义从基类 MarkupExtension 派生的类来创建的。大多数标记扩展都有 Extension 后缀（此命名约定类似于属性的 Attribute 后缀，你可以在第 15 章“反射”中阅读相关内容）。使用自定义标记扩展时，只需重写 ProvideValue 方法，该方法返回扩展的值。所需类型使用属性 MarkupExtensionReturnType 标注到类。使用 ProvideValue 方法时，会传递一个 IServiceProvider 对象。通过此接口可以查询不同的服务，例如 IProvideValueTarget 或 IXamlTypeResolver。IProvideValueTarget 可用于通过 TargetObject 和 TargetProperty 属性访问应用标记扩展的控件和属性。IXamlTypeResolver 可用于将 XAML 元素名称解析为 CLR 对象。自定义标记扩展类 CalculatorExtension 定义了属性 x 和 y 的

