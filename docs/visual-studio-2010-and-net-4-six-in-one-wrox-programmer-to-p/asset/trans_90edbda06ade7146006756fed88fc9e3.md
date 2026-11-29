

| 属性 | 描述 |
| :--- | :--- |
| SelectedTabItemIndex | 此整数索引存储“开始页”上当前选定选项卡的索引。 |
| SelectedSubItem1Index, SelectedSubItem2Index, SelectedSubItem3Index, SelectedSubItem4Index | 这些整数属性允许在“开始页”选项卡下提供最多四个层级。每个属性存储相关层级的当前选择索引。 |
| DTE | 此属性允许您访问 Visual Studio 的根 DTE 对象（即可从扩展使用的 Visual Studio 运行时对象模型的根对象）。 |

使用这些属性时，在 XAML 中可以使用 {Binding} 标记扩展。但是，若要从代码中访问它们，则需要采用变通方法。

让我们创建一个新的“开始页”扩展，以便您了解这些属性如何以编程方式使用。运行此扩展时，它将显示表 5-5 中汇总的上下文属性信息，如图 5-32 所示。

![](img/82380937858cf194794c233587bd3c1e_219_0.png)

图 5-32：显示上下文信息的“开始页”

使用“自定义开始页”模板创建新项目，并将其命名为 ContextStartPage。将 StartPage.xaml 文件中 MyControl 选项卡的名称更改为“VS 上下文”（此 TabItem 位于源文件的末尾附近）：

```
<TabItem Header="VS Context" Style="{DynamicResource StartPage.TabItemStyle}">
    <my:VSContextControl/>
</TabItem>
```

您将使用一些可在 Microsoft.VisualStudio.Shell.Interop.10.0 程序集中找到的互操作类型（该程序集随 Visual Studio 2010 SDK 一起部署），因此请从 ContextStartPageControl 项目添加对它的引用。Start Page 控件将不再显示简单文本，而是显示有关数据上下文属性的信息。

将 MyControl.xaml 文件重命名为 VSContextControl.xaml，并将 MyControl 用户控件重命名为 VSContextControl。将用户控件的主体更改为封装 ListBox 控件，如清单 5-7 所示。

![](img/82380937858cf194794c233587bd3c1e_220_0.png)

## 清单 5-7：VSContextControl.xaml

```
<UserControl x:Class="ContextStartPageControl.VSContextControl"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:vsfx="clr-namespace:Microsoft.VisualStudio.Shell;assembly=Microsoft.VisualStudio.Shell.10.0"
xmlns:ns="clr-namespace:ContextStartPageControl"
mc:Ignorable="d"
d:DesignHeight="300" d:DesignWidth="300">
<Grid Background="{DynamicResource {x:Static vsfx:VsBrushes.StartPageBackgroundKey}}"
DataContextChanged="Grid_DataContextChanged">
<Border Margin="20" CornerRadius="10" BorderThickness="3"
BorderBrush="{DynamicResource {x:Static vsfx:VsBrushes.StartPageSeparatorKey}}"
VerticalAlignment="Stretch"
VerticalContentAlignment="Stretch"
TextBlock.Foreground="{DynamicResource {x:Static vsfx:VsBrushes.StartPageTextBodyKey}}">
<TextBlock DockPanel.Dock="Top" FontSize="18"
HorizontalAlignment="Center" Margin="0,8,0,16">
Visual Studio Context Values:</TextBlock>
<ListBox x:Name="ContextValues" HorizontalAlignment="Stretch"
Margin="8" BorderThickness="0" Background="Transparent">
<DataTemplate>
<StackPanel Orientation="Horizontal"
TextBlock.FontSize="14"
TextBlock.Foreground="{DynamicResource {x:Static vsfx:VsBrushes.StartPageTextBodyKey}}">
<TextBlock Text="{Binding Name}" />
<TextBlock Text=":" />
<TextBlock Text="{Binding Value}" FontStyle="Italic"
TextWrapping="Wrap" />
</StackPanel>
</DataTemplate>
</ListBox>
</Border>
</Grid>
</UserControl>
```

## 清单 5-7（续）

```
</DockPanel>
</Border>
</Grid>
</UserControl>
```

代码文件 [VSContextControl.xaml] 可在 Wrox.com 上下载。

此代码不包含任何特殊内容。此源未使用默认的 ListBox 外观，而是为图 5-32 所示的列表框定义了一个简单的 ItemTemplate。将 ContextItem.cs 文件添加到 ContextStartPageControl 项目中，以封装有关上下文属性的信息。这包含一个非常简单的数据对象，如清单 5-8 所示。

## 清单 5-8：ContextItem.cs

```csharp
namespace ContextStartPageControl
{
    public class ContextItem
    {
        public ContextItem(string name, string value)
        {
            Name = name;
            Value = value;
        }
        public string Name { get; private set; }
        public string Value { get; private set; }
    }
}
```

代码文件 [ContextItem.cs] 可在 Wrox.com 上下载。

大部分工作是在 VSContextControl 的代码隐藏文件中完成的。当控件的 DataContext 属性被设置，或当前数据上下文背后的任何属性发生更改时，它会响应相应事件。当发生任何此类更改时，ListBox 的内容会刷新，如清单 5-9 所示。

## 清单 5-9：VSContextControl.xaml.cs

```csharp
using System.Windows;
using System.Windows.Controls;
using Microsoft.Internal.VisualStudio.PlatformUI;
using System.Linq;
namespace ContextStartPageControl
{
    public partial class VSContextControl : UserControl
    {
        public VSContextControl()
        {
            InitializeComponent();
        }

        private void Grid_DataContextChanged(object sender,
            DependencyPropertyChangedEventArgs e)
        {
            var context = e.NewValue as DataSource;
            if (context == null) return;
            context.PropertyChanged += ContextPropertyChanged;
            RefreshContext(context);
        }

        void ContextPropertyChanged(object sender,
            System.ComponentModel.PropertyChangedEventArgs e)
        {
            var context = sender as DataSource;
            if (context == null) RefreshContext(context);
        }

        private void RefreshContext(DataSource context)
        {
            ContextValues.Items.Clear();
            AddIntrinsicPropertyValue(context, "CustomizationEnabled");
            AddIntrinsicPropertyValue(context, "ClosePageOnOpenProject");
            AddIntrinsicPropertyValue(context, "ShowPageAtStartup");
            AddIntrinsicPropertyValue(context, "Source");
            AddIntrinsicPropertyValue(context, "ExtensionId");
            AddIntrinsicPropertyValue(context, "WebProjectsSupported");
            AddIntrinsicPropertyValue(context, "TeamFoundationClientSupported");
            AddDataSourcePropertyValue(context, "Links");
            AddDataSourcePropertyValue(context, "Background");
            AddDataSourcePropertyValue(context, "Race");
            AddIntrinsicPropertyValue(context, "SelectedProjects");
            AddIntrinsicPropertyValue(context, "SelectedTabItemIndex");
            AddIntrinsicPropertyValue(context, "SelectedSubItemIndex");
            AddIntrinsicPropertyValue(context, "SelectedSubItem2Index");
            AddIntrinsicPropertyValue(context, "SelectedSubItem3Index");
            AddIntrinsicPropertyValue(context, "SelectedSubItem4Index");
        }

        private void AddIntrinsicPropertyValue(DataSource source, string propName)
        {
            var prop = source.GetValue(propName);
            ContextValues.Items.Add(new ContextItem(propName, prop.ToString()));
        }

        private void AddDataSourcePropertyValue(DataSource source, string propName)
        {
            var props = source.GetValue(propName) as DataSource;
            if (props == null) return;
            var propNames = string.Concat(
                props.Properties.Select(prop => prop.Name + ";"));
            ContextValues.Items.Add(
                new ContextItem(propName, string.Format("Properties ({0}): {1}",
                props.Properties.Count(), propNames)));
        }
}
```

代码文件 [VSContextControl.xaml.cs] 可在 Wrox.com 上下载。

Grid_DataContextChanged 方法在控件的数据上下文被设置时捕获相应事件。当 Visual Studio 解析 StartPage.xaml 文件并实例化 LayoutRoot 网格时，会引发此事件。可以通过 e.NewValue 属性访问上下文，其类型应为 DataSource 类的实例（在 Microsoft.Internal.VisualStudio.PlatformUI 命名空间中声明）。方法体使用 ContextPropertyChanged 处理程序方法订阅 PropertyChanged 事件。您可以尝试页面如何响应属性更改。您可以选中或取消选中“项目加载后关闭页面”和“启动时显示页面”复选框。在“VS 上下文”选项卡上，“CustomizationEnabled”和“ClosePageOnOpenProject”属性值将相应更改。

如果数据上下文或其任何属性发生更改，RefreshContext 方法将根据当前属性值设置列表。AddIntrinsicPropertyValue 方法处理内在属性（具有布尔值或字符串值），而 AddDataSourcePropertyValue 方法显示具有 DataSource 值的其他属性。

DataSource 类提供 GetValue 方法来查询其参数中指定的属性的值。此方法返回的值是 System.Object，可以转换为属性背后的本机类型。对于所有内在属性，ToString() 方法检索属性值的字符串表示形式，因此可以直接显示。

存在一些属性（例如，“Links”），在使用 GetValue 查询其值时会检索 DataSource。使用 Properties 枚举——请注意，它不是集合——您可以获取 DataSource 实例属性的类型和名称等元数据。如清单 5-9 所示，AddDataSourcePropertyValue 只是简单地连接这些属性名称。

## 访问 Visual Studio 对象模型

表 5-5 列出了作为“开始页”数据上下文一部分的 DTE 属性。使用此属性，您可以访问 Visual Studio 的对象模型。该模型的根是 DTE 对象（与其访问器属性同名），您可以利用它以编程方式执行 Visual Studio 的各种任务。

