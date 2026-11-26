

```
<DataTemplate>
    <HyperlinkButton Content="{Binding Path=Name}"
    HorizontalAlignment="Center" VerticalAlignment="Center"
    Foreground="#FF0000FF" />
    </DataTemplate>
    </data:DataGridTemplateColumn.CellTemplate>
    </data:DataGridTemplateColumn>
    </data:DataGrid.Columns>
    </data:DataGrid>
```

代码片段 MainPage.xaml 位于 DataGridExample 项目中。

填充 DataGrid 控件很简单，只需一行代码。只需将 ItemsSource 属性设置为对象集合。在以下代码中，CustomFoodsGrid 的 ItemsSource 属性绑定到 Food 对象集合。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_46_0.png)

```
public class Food
{
    public int ID { get; set; }
    public string Name { get; set; }

    public Food(int id, string name)
    {
        this.ID = id;
        this.Name = name;
    }
}

public MainPage()
{
    InitializeComponent();

    CustomFoodsGrid.ItemsSource = new List<Food>
    {
        new Food(1, "Bagel With Cream Cheese"),
        new Food(2, "Deli Sandwich"),
        new Food(3, "Cheeseburger"),
        new Food(4, "Root Beer"),
        new Food(5, "Chocolate Ice Cream")
    };
}
```

代码片段 MainPage.xaml.cs 位于 DataGridExample 项目中。

数据绑定发生后，DataGrid 会负责以表格格式显示食物数据，并带有漂亮的默认样式。图 2-2 显示了 DataGrid 显示数据，其中 FoodName 列由自定义 DataGridTemplateColumn 声明中声明的 HyperlinkButton 控件表示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_47_0.png)

图 2-2

## 使用 DataForm 进行丰富的数据录入

既然你已经了解在 DataGrid 中显示数据是多么容易，让我们来看看新的 DataForm 控件如何为用户提供一种呈现丰富数据录入表单的绝佳方式。与 DataGrid 一样，要使用 DataForm，你需要向项目添加新的引用。DataForm 是新 Silverlight Toolkit 的一部分，因此你需要添加对 System.Windows.Controls.Data.DataForm.Toolkit 的引用。再次提醒，在将控件添加到页面之前，不要忘记将命名空间添加到 XAML 中。清单 2-1 显示了向页面添加 DataForm 控件所需的 XAML 代码。

## 清单 2-1: MainPage.xaml（位于 DataFormExample 项目中）

```
<UserControl x:Class="DataFormExample.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:dataForm="clr-namespace:System.Windows.Controls;
    assembly=System.Windows.Controls.Data.DataForm.Toolkit">
    <Grid x:Name="LayoutRoot" Background="White">
        <dataForm:DataForm x:Name="CustomFoodDataForm" />
    </Grid>
</UserControl>
```

使用 DataForm 就像将业务对象分配给 DataForm 的 CurrentItem 属性一样简单。DataForm 会通过查看业务对象中的任何公共属性来完成大部分工作。默认情况下，所有公共属性都会添加到显示的表单中。再次说明，这只需一行代码即可完成。例如，要创建一个允许用户修改特定食物属性的 DataForm，你可以简单地添加以下代码行：

```
CustomFoodDataForm.CurrentItem = new Food(1, "Cheeseburger");
```

如果 Food 类带有公共设置方法的 FoodName 属性，将显示类似图 2-3 中所示的 DataForm，允许用户更新 FoodName。这一切只需一行代码——最重要的是——无需像以前版本的 Silverlight 中那样，手动使用 Grid、TextBlock 和 TextBox 控件创建数据录入表单。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_48_0.png)

图 2-3

> 虽然这是使用 DataForm 的一个非常简单的示例，但我将在食物、锻炼和测量日志章节中提供对该控件更广泛的回顾。在这些章节中，你将使用新的 DataForm 控件，让用户不仅可以修改这些日志中的条目，还可以创建自定义食物、锻炼和测量值。

## 使用 DataPager 提供分页

Silverlight 的另一个绝佳新增功能是 DataPager 控件。该控件简化了对在 DataGrid 中显示的大型结果集进行分页的操作。与 DataForm 类似，DataPager 控件位于 System.Windows.Controls.Data 程序集中。只需确保像之前一样，既向项目添加引用，也向 XAML 添加命名空间。负责设置分页机制的属性是 Source 属性。该属性接受包含 Path 和 ElementName 特性的绑定表达式。Path 需要设置为包含要分页数据的控件的属性，在大多数情况下，这将是 DataGrid 控件的 ItemsSource 属性。ElementName 特性设置为 Path 特性中先前指定的数据源的所有者。同样，在大多数情况下，这将是 DataGrid 控件本身。你还可以指定 PageSize 属性，它限制控件在任何给定时间显示的行数。清单 2-2 在之前示例的基础上，通过向 XAML 添加 DataPager 声明来连接先前声明的 CustomFoodsGrid：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_49_0.png)

## 清单 2-2: MainPage.xaml（位于 DataPagerExample 项目中）

```
<UserControl x:Class="DataPagerExample.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    xmlns:my="clr-namespace:CustomControls;assembly=CustomControls.Data">
    <Grid x:Name="LayoutRoot" Background="White">
        <data:DataGrid x:Name="CustomFoodsGrid" />
        <data:DataPager x:Name="CustomFoodsDataPager" Source="{Binding
ElementName=CustomFoodsGrid, Path=ItemsSource}" PageSize="10" />
    </Grid>
</UserControl>
```

需要注意的是，尽管在之前的示例中，你只是将泛型 List<Food> 集合绑定到 DataGrid 来呈现数据，但 DataPager 要求数据存储在实现新 IPagedCollectionView 接口的对象中。如果你更新之前的示例以反映此更改，并向 List 中添加足够的 Food 对象以创建分页场景，你将拥有清单 2-3 中显示的以下代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_49_1.png)

## 清单 2-3: MainPage.xaml.cs（位于 DataPagerExample 项目中）

```
using System;
using System.Collections.Generic;
using System.Windows.Controls;
using System.Windows.Data;
namespace DataPagerExample
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();

            List<Food> foods = new List<Food>();

            for (int index = 0; index < 100; index++)
                foods.Add(new Food(index, String.Format("Custom Food {0}", index));

            CustomFoodsGrid.ItemsSource = new PagedCollectionView(foods);
        }

        public class Food
        {
            public int ID { get; set; }
            public string Name { get; set; }

            public Food(int id, string name)
            {
                this.ID = id;
                this.Name = name;
            }
        }
    }
}
```

如你所见，你只需创建一个大型 Food 对象列表，并将 `List<Food>` 分配给新的 `PagedCollectionView`。`PagedCollectionView` 包含用于 `IEnumerable` 的构造函数，因此你仍然可以使用泛型 `List<T>` 或任何其他实现此接口的集合对象。此时运行此示例将为你提供一个 `DataGrid`，它一次只显示 10 行，并包含非常用户友好的分页控件。图 2-4 显示了 `DataPager` 在仅使用默认分页设置和样式时的运行情况。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_50_0.png)

图 2-4

