

```
<local:PersonNameConverter x:Key="personNameConverter" />
<Window.Resources>
<Grid DataContext="{StaticResource person1}">
<StackPanel>
<TextBox.Text>
<MultiBinding Converter="{StaticResource personNameConverter}" >
<MultiBinding.ConverterParameter>
<x:Static Member="local:FormattingOption.FirstLast"/>
</MultiBinding.ConverterParameter>
<Binding Path="FirstName" />
<Binding Path="LastName" />
</MultiBinding>
</TextBox.Text>
</StackPanel>
</Grid>
</Window>
```

代码片段 MultiBindingDemo/MainWindow.xaml

多值转换器实现了 IMultiValueConverter 接口。该接口定义了两个方法，Convert() 和 ConvertBack()。Convert() 从数据源接收第一个参数中的多个值，并向目标返回一个值。通过该实现，根据参数的值是 FirstLast 还是 LastFirst，结果的创建方式不同：

```
using System;
using System.Globalization;
using System.Windows.Data;
namespace Wrox.ProCSharp.MPF
{
public class PersonNameConverter : IMultiValueConverter
{
public object Convert(object[] values, Type targetType, object parameter,
CultureInfo culture)
{
switch (parameter as string)
{
case "firstlast":
return values[0] + " " + values[1];
case "lastfirst":
return values[1] + ", " + values[0];
default:
throw new ArgumentException(
String.Format("Invalid argument {0}", parameter));
}
}
public object[] ConvertBack(object value, Type[] targetTypes,
object parameter, CultureInfo culture)
{
throw new NotSupportedException();
}
}
}
```

代码片段 MultiBindingDemo/MainWindow.xaml.cs

## 优先级绑定

PriorityBinding 使绑定到不易立即获取的数据变得容易。如果使用 PriorityBinding 需要时间才能获取结果，可以向用户通知进度，让他知道要等待。

为说明优先级绑定，请使用 PriorityBindingDemo 项目创建 Data 类。访问 ProcessSomeData 属性需要一些时间，通过调用 Thread.Sleep() 方法来模拟：

```
public class Data
{
    public string ProcessSomeData
    {
        get
        {
            Thread.Sleep(8000);
            return "the final result is here";
        }
    }
}
```

Information 类向用户提供信息。属性 Info1 中的信息会立即返回，而 Info2 属性在五秒后返回信息。在实际实现中，此类可以与处理类关联，以便为用户提供预计的时间范围：

```
public class Information
{
    public string Info1
    {
        get
        {
            return "please wait..."
        }
    }
    public string Info2
    {
        get
        {
            Thread.Sleep(5000);
            return "please wait a little more";
        }
    }
}
```

在 MainWindow.xaml 文件中，Data 和 Information 类在 Window 的资源中被引用和初始化：

```
<Window.Resources>
    <local:Data x:Key="data1" />
    <local:Information x:Key="info" />
</Window.Resources>
```

PriorityBinding 在 Label 的 Content 属性中用于替代普通绑定。优先级绑定由多个绑定元素组成，除最后一个元素外，所有元素的 IsAsync 属性均设置为 True。因此，如果第一个绑定表达式的结果无法立即获取，绑定过程将选择下一个。第一个绑定引用 Data 类中需要一些时间的 ProcessSomeData 属性。因此，下一个绑定发挥作用并引用 Information 类的 Info2 属性。Info2 不会立即返回结果，并且由于设置了 IsAsync，绑定过程不会等待，而是继续到下一个绑定。最后一个绑定使用 Info1 属性并立即返回结果。如果它不立即返回结果，您将等待结果，因为 IsAsync 设置为默认值 False：

```
<Label>
<Label.Content>
<PriorityBinding>
<Binding Path="ProcessSomeData" Source="{StaticResource data1}" />
<Binding IsAsync="True" />
<Binding Path="Info2" Source="{StaticResource info}" />
<Binding Path="Info1" Source="{StaticResource info}" IsAsync="False" />
</PriorityBinding>
</Label.Content>
</Label>
```

启动应用程序后，您可以在用户界面中看到消息“请等待”。几秒后，来自 Info2 属性的结果作为“请再等待一会儿”返回。它替换了 Info1 的输出。最后，来自 ProcessSomeData 的结果再次替换输出。

## 值转换

让我们回到 BooksDemo 应用程序。图书的作者在用户界面中仍然缺失。如果将 Authors 属性绑定到 Label 元素，将调用 Array 类的 ToString() 方法，该方法返回类型名称。一个解决方案是将 Authors 属性绑定到 ListBox。对于 ListBox，可以为特定视图定义模板。另一个解决方案是将 Authors 属性返回的字符串数组转换为字符串，并使用该字符串进行绑定。

StringArrayConverter 类将字符串数组转换为字符串。WPF 转换器类必须实现 System.Windows.Data 命名空间中的 IValueConverter 接口。该接口定义了 Convert() 和 ConvertBack() 方法。使用 StringArrayConverter 时，Convert() 方法使用 String.Join() 方法将变量 value 中的字符串数组转换为字符串。Join() 的分隔符参数来自 Convert() 方法接收的变量 parameter。

> 有关 String 类方法的更多信息，请参阅第 9 章“字符串和正则表达式。”

```
using System;
using System.Diagnostics.Contracts;
using System.Globalization;
using System.Windows.Data;

namespace Wrox.ProCSharp.WPF.Utilities
{
[ValueConversion(typeof(string[]), typeof(string))]
class StringArrayConverter : IValueConverter
{
public object Convert(object value, Type targetType, object parameter,
CultureInfo culture)
{
Contract.Requires(value is string[]);
Contract.Requires(parameter is string);
string[] stringCollection = (string[])value;
string separator = (string)parameter;
return String.Join(separator, stringCollection);
}
public object ConvertBack(object value, Type targetType, object parameter,
CultureInfo culture)
{
    throw new NotImplementedException();
}
}
}
```

代码片段 BooksDemo/Utilities/Information.cs

在 XAML 代码中，可以将 StringArrayConverter 类声明为资源，以便从 Binding 标记扩展引用它：

```
<UserControl x:Class="Wrox.ProCSharp.WPF.BooksUC"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:local="clr-namespace:Wrox.ProCSharp.WPF.Data"
    xmlns:utilities="clr-namespace:Wrox.ProCSharp.WPF.Utilities"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="300">
    <UserControl.Resources>
        <utilities:StringArrayConverter x:Key="stringArrayConverter" />
        <ObjectDataProvider x:Key="Books" ObjectType="{x:Type local:BookFactory}"
            MethodName="GetBooks" />
    </UserControl.Resources>
    <!--- ... -->
</UserControl>
```

代码片段 BooksDemo/BooksUC.xaml

为了实现多行输出，声明了一个 TextBlock 元素，并将 TextWrapping 属性设置为 Wrap，以便可以显示多个作者。在 Binding 标记扩展中，Path 设置为 Authors，该属性定义为返回字符串数组的属性。字符串数组由 Converter 属性定义的资源 stringArrayConverter 进行转换。转换器实现的 Convert 方法接收 ConverterParameter ', ' 作为输入，以分隔作者：

```
<TextBlock Text="{Binding Authors,
    Converter={StaticResource stringArrayConverter},
    ConverterParameter=', ',
    Grid.Row='3' Grid.Column='1' Margin='5'
    VerticalAlignment='Center' TextWrapping='Wrap' />
```

图 36-8 显示了图书详细信息，包括作者。

![](img/70ec1e507fa16a933b9a183760a019c9_1113_0.png)

图 36-8

