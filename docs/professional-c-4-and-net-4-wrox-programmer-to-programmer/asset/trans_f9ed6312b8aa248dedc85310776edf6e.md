

```
var app = new Application();
app.Run(w);
}
}
```

code snippet CodeIntro/Program.cs

可以使用 XAML 代码创建类似的 UI。与之前一样，创建了一个包含 Button 元素的 Window 元素。Window 元素除了设置内容外，还设置了 Title 属性。

```
<Window x:Class="Wrox.ProCSharp.XAML.MainWindow"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
Title="XAML Demo" Height="350" Width="525">
<Button Content="Click Me!" />
</Window>
```

code snippet XAMLIntro/MainWindow.xaml

当然，之前缺少 Application 实例。这也可以使用 XAML 定义。在 Application 元素中，设置了 StartupUri 属性，它链接到包含主窗口的 XAML 文件。

```
<Application x:Class="Wrox.ProCSharp.XAML.App"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
StartupUri="MainWindow.xaml">
<Application.Resources>
</Application.Resources>
</Application>
```

code snippet XAMLIntro/App.xaml

## 使用自定义 .NET 类

要在 XAML 代码中使用自定义 .NET 类，只需在 XAML 中声明 .NET 命名空间，并定义 XML 别名。为演示此功能，定义了一个带有 FirstName 和 LastName 属性的简单 Person 类，如下所示。

```
namespace Wrox.ProCSharp.XAML
{
public class Person
{
public string FirstName { get; set; }
public string LastName { get; set; }
public override string ToString()
{
return string.Format("{0} {1}", FirstName, LastName);
}
}
}
```

code snippet DemoLib/Person.cs

在 XAML 中，定义了名为 local 的 XML 命名空间别名，它映射到 .NET 命名空间 Wrox.ProCSharp.XAML。现在可以使用该别名使用此命名空间中的所有类。在 XAML 代码中添加了一个包含 Person 类型项的 ListBox。使用 XAML 属性，设置了 FirstName 和 LastName 属性的值。运行应用程序时，ToString() 方法的输出将显示在 ListBox 中。

```
<Window x:Class="Wrox.ProCSharp.XAML.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:Wrox.ProCSharp.XAML"
    Title="XAML Demo" Height="350" Width="525">
    <StackPanel>
        <Button Content="Click Me!" />
        <ListBox>
            <local:Person FirstName="Stephanie" LastName="Nagel" />
            <local:Person FirstName="Angela" LastName="Schoeberl" />
        </ListBox>
    </StackPanel>
</Window>
```

> 如果 .NET 命名空间不与 XAML 代码位于同一程序集中，则还必须在 XML 命名空间别名中包含程序集名称，例如，xmlns:local="clr-namespace:Wrox.ProCSharp.XAML;assembly=XAMLIntro"。

要将 .NET 命名空间映射到 XML 命名空间，可以使用程序集属性 xmlnsDefinition。该属性的一个参数定义 XML 命名空间，另一个参数定义 .NET 命名空间。使用此属性，还可以将多个 .NET 命名空间映射到单个 XML 命名空间。

```
[assembly: XmlnsDefinition("http://www.wrox.com/Schemas/2010", "Wrox.ProCSharp.XAML")]
```

设置此属性后，可以更改 XAML 代码中的命名空间声明，使其映射到 XML 命名空间。

```
<Window x:Class="Wrox.ProCSharp.XAML.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:ns="http://www.wrox.com/Schemas/2010"
    xmlns:local="clr-namespace:Wrox.ProCSharp.XAML"
    Title="XAML Demo" Height="350" Width="525">
    <StackPanel>
        <Button Content="Click Me!" />
        <ListBox>
            <local:Person FirstName="Stephanie" LastName="Nagel" />
            <local:Person FirstName="Angela" LastName="Schoeberl" />
        </ListBox>
    </StackPanel>
</Window>
```

## 属性作为特性

只要属性类型可以表示为字符串，或者存在从字符串到属性类型的转换，就可以将属性设置为特性。以下代码片段使用特性设置 Button 元素的 Content 和 Background 属性。Content 属性的类型为 object，因此也接受字符串。Background 属性的类型为 Brush。Brush 类型将 BrushConverter 类定义为转换器类，并使用 TypeConverter 特性对该类进行注释。BrushConverter 使用颜色列表，从 ConvertFromString() 方法返回一个 SolidColorBrush。

```
<Button Content="Click Me!" Background="LightGoldenrodYellow" />
```

类型转换器派生自 System.ComponentModel 命名空间中的基类 TypeConverter。需要转换的类的类型使用 TypeConverter 特性定义类型转换器。WPF 使用许多类型转换器将 XML 特性转换为特定类型。ColorConverter、FontFamilyConverter、PathFigureCollectionConverter、ThicknessConverter、GeometryConverter 只是大量类型转换器中的几个。

## 属性作为元素

也始终可以使用元素语法为属性提供值。Button 类的 Background 属性可以使用子元素 Button.Background 进行设置。这样可以将更复杂的画笔（例如 LinearGradientBrush）应用到此属性，如示例所示。

在示例中设置内容时，既不使用 Content 特性，也不使用 Button.Content 元素来写入内容；而是将内容直接作为子值写入到 Button 元素中。之所以可能，是因为 Button 类的基类（ContentControl）上应用了 ContentProperty 特性，该特性将 Content 属性标记为 ContentProperty：[ContentProperty ("Content")]。使用此类标记的属性，可以将属性的值写入子元素。

```
<Button>
    Click Me!
    <Button.Background>
        <LinearGradientBrush StartPoint="0.5, 0.0" EndPoint="0.5, 1.0">
            <GradientStop Offset="0" Color="Yellow" />
            <GradientStop Offset="0.3" Color="Orange" />
            <GradientStop Offset="0.7" Color="Red" />
            <GradientStop Offset="1" Color="DarkRed" />
        </LinearGradientBrush>
    </Button.Background>
</Button>
```

code snippet XAMLSyntax/MainWindow.xaml

## 必需的 .NET 类型

在 XAML 2006 中，核心 .NET 类型需要像所有其他 .NET 类一样从 XML 命名空间引用，例如，使用 sys 别名的 String，如下所示：

```
<sys:String xmlns:sys="clr-namespace:System;assembly=mscorlib">String</sys:String>
```

XAML 2009 使用 x 别名定义了 String、Boolean、Object、Decimal、Double、Int32 等类型。

```
<x:String>Simple String</x:String>
```

## 集合

在包含 Person 元素的 ListBox 中，您已经在 XAML 中见过集合。在 ListBox 中，项已直接定义为子元素。同样，LinearGradientBrush 包含 GradientStop 元素的集合。之所以可能，是因为基类 ItemsControl 将 ContentProperty 属性设置为类的 Items 属性，而 GradientBrush 基类将 ContentProperty 属性设置为 GradientStops。

下面显示了一个更长的版本，它通过直接设置 GradientStops 属性并将 GradientStopCollection 元素定义为其子元素来定义背景：

```
<Button Click="OnButtonClick">
    Click Me!
    <Button.Background>
        <LinearGradientBrush StartPoint="0.5, 0.0" EndPoint="0.5, 1.0">
            <LinearGradientBrush.GradientStops>
                <GradientStopCollection>
                    <GradientStop Offset="0.0" Color="Yellow" />
                    <GradientStop Offset="0.3" Color="Orange" />
                    <GradientStop Offset="0.7" Color="Red" />
                    <GradientStop Offset="1.0" Color="Burlywood" />
                </GradientStopCollection>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </Button.Background>
</Button>
```

code snippet XAMLSyntax/MainWindow.xaml

要定义数组，可以使用 x:Array 扩展。x:Array 扩展具有一个 Type 属性，您可以在其中指定数组项的类型。

```
<x:Array Type="local:Person">
    <local:Person FirstName="Stephanie" LastName="Nagel" />
    <local:Person FirstName="Angela" LastName="Schoeberl" />
</x:Array>
```

XAML 2006 不支持泛型，因此要从 XAML 使用泛型集合类，需要定义一个从泛型类派生的非泛型类，并使用非泛型类。在 XAML 2009 中，泛型直接在 XAML 中受支持，使用 x:TypeArguments 定义泛型类型，如下所示使用 ObservableCollection<T>。

```
<ObservableCollection x:TypeArguments="local:Person">
    <local:Person FirstName="Stephanie" LastName="Nagel" />
    <local:Person FirstName="Angela" LastName="Schoeberl" />
</ObservableCollection>
```

## 构造函数

如果类没有默认构造函数，则无法在 XAML 2006 中使用。使用 XAML 2009，可以使用 x:Arguments 调用带参数的构造函数。下面是使用需要两个字符串参数的构造函数实例化的 Person 类。

```
<local:Person>
    <x:Arguments>
        <x:String>Stephanie</x:String>
        <x:String>Nagel</x:String>
    </x:Arguments>
</local:Person>
```

## 依赖属性

WPF 使用依赖属性进行数据绑定、动画、属性更改通知、样式等。对于数据绑定，与 .NET 属性源绑定的 UI 元素的属性必须是依赖属性。

从外部看，依赖属性看起来像普通的 .NET 属性。但是，使用普通的 .NET 属性时，通常还会定义由属性的 get 和 set 访问器访问的数据成员。

