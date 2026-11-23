

xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:local="clr-namespace:FormulaDemo"
mc:Ignorable="d"
d:DesignHeight="300" d:DesignWidth="300">
<Grid>
    <TreeView ItemsSource="{Binding}">
        <TreeView.Resources>
            <HierarchicalDataTemplate DataType="{x:Type local:Championship}"
                ItemsSource="{Binding Races.Value}">
                <TextBlock Text="{Binding Year}" />
            </HierarchicalDataTemplate>
            <HierarchicalDataTemplate DataType="{x:Type local:F1Race}"
                ItemsSource="{Binding Results.Value}">
                <StackPanel Orientation="Horizontal">
                    <TextBlock Text="{Binding Country}" Margin="5,0,5,0" />
                    <TextBlock Text="{Binding Date, StringFormat=d}" Margin="-5,0,5,0" />
                </StackPanel>
            </HierarchicalDataTemplate>
            <DataTemplate DataType="{x:Type local:F1RaceResult}">
                <StackPanel Orientation="Horizontal">
                    <TextBlock Text="{Binding Position}" Margin="5,0,5,0" />
                    <TextBlock Text="{Binding Racer}" Margin="5,0,0,0" />
                    <TextBlock Text="{Binding Car}" />
                </StackPanel>
            </DataTemplate>
        </TreeView.Resources>
    </TreeView>
</Grid>
</UserControl>

现在来看填充层级控件的代码。在XAML代码的代码隐藏文件中，DataContext被赋值给Years属性。Years属性使用LINQ查询，而不是ADO.NET Entity Framework数据上下文，来获取数据库中所有Formula 1赛车比赛的年份，并为每个年份创建一个新的Championship对象。使用Championship类的实例，设置year属性。此数据还具有Races属性，用于返回该年份的比赛，但此信息尚未填充（代码文件FormulaDemo/TreeUC.xaml.cs）：

```
using System.Collections.Generic;
using System.Linq;
using System.Windows.Controls;

namespace FormulaDemo
{
    public partial class TreeUC : UserControl
    {
        public FormulaEntities data = new FormulaEntities();

        public TreeUC()
        {
            InitializeComponent();
            this.DataContext = Years;
        }

        public IEnumerable<Championship> Years
        {
            get
            {
                F1DataContext.Data = data;
                return data.Races.Select(r => new Championship
                {
                    Year = r.Date.Year
                }).Distinct().OrderBy(c => c.Year);
            }
        }
    }
}
```

Championship类为year具有一个简单的自动属性。Races属性的类型是Lazy<IEnumerable<F1Race>>。Lazy<T>类是随.NET 4引入的，用于延迟初始化。使用TreeView控件时，这非常方便。如果树背后的数据量很大，且你不希望预先加载整棵树，而仅在用户进行选择时加载，可以使用延迟加载。使用Lazy<T>类的构造函数，会使用委托Func<IEnumerable<F1Race>>。通过此委托，需要返回IEnumerable<F1Race>。分配给委托的Lambda表达式的实现，使用LINQ查询来创建一组F1Race对象，这些对象已分配Date和Country属性（代码文件FormulaDemo/Championship.cs）：

```
public class Championship
{
    public int Year { get; set; }
    public Lazy<IEnumerable<F1Race>> Races
    {
        get
        {
            return new Lazy<IEnumerable<F1Race>>(() =>
            {
                return from r in F1DataContext.Data.Races
                where r.Date.Year == Year
                orderby r.Date
                select new F1Race
                {
                    Date = r.Date,
                    Country = r.Circuit.Country
                };
            });
        }
    }
}
```

F1Race类再次定义了Results属性，该属性使用Lazy<T>类型来返回一组F1RaceResult对象（代码文件FormulaDemo/F1Race.cs）：

```
public class F1Race
{
    public string Country { get; set; }
    public DateTime Date { get; set; }
    public Lazy<IEnumerable<F1RaceResult>> Results
    {
        get
        {
            return new Lazy<IEnumerable<F1RaceResult>>(() =>
            {
                return from rr in F1DataContext.Data.RaceResults
                where rr.Race_Date == this.Date
                select new F1RaceResult
                {
                    Position = rr.Position,
                    Racer = rr.Racer.FirstName + " " + rr.Racer.LastName,
                    Car = rr.Team.Name
                };
            });
        }
    }
}
```

层级结构中的最后一个类是F1RaceResult，它是Position、Racer和Car的简单数据容器（代码文件Formula1Demo/Championship.cs）：

```
public class F1RaceResult
{
    public int Position { get; set; }
    public string Racer { get; set; }
    public string Car { get; set; }
}
```

运行应用程序时，你最初可以在树视图中看到所有锦标赛的年份。由于绑定，下一级已经被访问——每个Championship对象已关联F1Race对象。用户不需要等待年份后的第一级或带有小三角形默认外观的打开年份。如图36-17所示，年份1984已打开。一旦用户单击某个年份以查看第二级绑定，第三级即完成，并检索比赛结果。

![](img/9fdff676649c44eb6299d9627f96c2c3_1202_0.png)

图36-17

当然，你也可以自定义TreeView控件，并为完整模板或视图中的项定义不同的样式。

## 数据网格

若要使用行和列来显示和编辑数据，可以使用DataGrid控件。DataGrid控件是一个ItemsControl，并定义了ItemsSource属性，该属性绑定到一个集合。此用户界面的XAML代码还定义了两个用于分页功能的RepeatButton控件。与一次性加载所有比赛信息不同，使用分页，以便用户可以逐页浏览。在简单场景中，只需分配DataGrid的ItemsSource属性。默认情况下，DataGrid根据绑定数据的属性创建列（XAML文件FormulaDemo/GridUC.xaml）：

```
<UserControl x:Class="FormulaDemo.GridUC"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="300">
    <Grid>
        <Grid.RowDefinitions>
            <RepeatButton Margin="5" Click="OnPrevious">Previous</RepeatButton>
            <RepeatButton Margin="5" Click="OnNext">Next</RepeatButton>
        </Grid.RowDefinitions>
        <StackPanel Orientation="Horizontal" Grid.Row="0">
            <Button Click="OnPrevious">Previous</Button>
            <Button Click="OnNext">Next</Button>
        </StackPanel>
        <DataGrid Grid.Row="1" ItemsSource="{Binding}" />
    </Grid>
</UserControl>
```

代码隐藏使用与之前TreeView示例相同的Formula数据库。UserControl的DataContext设置为Races属性。该属性返回IEnumerable<object>。与分配强类型枚举不同，使用一个对象，以便可以通过LINQ查询创建匿名类。LINQ查询创建一个带有Year、Country、Position、Racer和Car属性的匿名类，并使用一个组件来访问比赛和RaceResults。它还访问查询中的其他匿名类，并使用Skip和Take方法来实现分页功能。页面大小固定为50项，当前页面随OnNext和OnPrevious处理程序更改（代码文件FormulaDemo/GridUC.xaml.cs）：

```
using System.Collections.Generic;
using System.Linq;
using System.Windows;
using System.Windows.Controls;

namespace FormulaDemo
{
    public partial class GridUC : UserControl
    {
        private int currentPage = 0;
        private int pageSize = 50;
        private FormulaEntities data = new FormulaEntities();
        public GridUC()
        {
            InitializeComponent();
            this.DataContext = Races;
        }

        public IEnumerable<object> Races
        {
            get
            {
                return (from r in data.Races
                    from rr in r.RaceResults
                    orderby r.Date ascending
                    select new
                    {
                        r.Date.Year,
                        r.Circuit.Country,
                        rr.Position,
```

