
塔比莎太太给莫佩特和米滕斯穿上干净的围裙和胸衣；然后她从抽屉柜里拿出各种优雅而不舒适的衣服，给她的儿子托马斯打扮一番。

![](img/9d61d99743d35bdf4f16b955a5508be2_132_0.png)

汤姆·小猫非常肥胖，而且他长大了；好几颗纽扣崩开了。他母亲又把它们缝了上去。

![](img/9d61d99743d35bdf4f16b955a5508be2_132_1.png)

## 更花哨的 StackPanel 项目

我之前提到过，我会向你展示一个程序，该程序显示所有141个可用的Windows运行时颜色，以及它们的名称和RGB值。我的第一个示例名为ColorList1，但让我们先从完成程序的屏幕截图开始，以便你可以看到目标：

![](img/9d61d99743d35bdf4f16b955a5508be2_133_0.png)

该程序总共包含283个StackPanel元素。141种颜色中的每一种都有一对：一个垂直StackPanel是两个TextBlock元素的父级，一个水平StackPanel是一个Rectangle和垂直StackPanel的父级。然后，所有水平StackPanel元素都是ScrollViewer中主垂直StackPanel的子级。XAML文件负责居中该StackPanel：

项目：ColorList | 文件：BlankPage.xaml（摘录）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <ScrollViewer>
        <StackPanel Name="StackPanel"
            HorizontalAlignment="Center" />
    </ScrollViewer>
</Grid>
```

在枚举Colors类的静态属性时，代码隐藏文件中的构造函数为每个项构建嵌套的StackPanel元素：

项目：ColorList | 文件：BlankPage.xaml（摘录）

```csharp
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        IEnumerable<PropertyInfo> properties = typeof(Colors).GetTypeInfo().DeclaredProperties;

        foreach (PropertyInfo property in properties)
        {
            Color clr = (Color)property.GetValue(null);

            StackPanel vertStackPanel = new StackPanel
            {
                VerticalAlignment = VerticalAlignment.Center
            };
            TextBlock txtblkName = new TextBlock
            {
                Text = property.Name,
                FontSize = 24
            };
            vertStackPanel.Children.Add(txtblkName);

            TextBlock txtblkRgb = new TextBlock
            {
                Text = String.Format("{0:X2}-{1:X2}-{2:X2}-{3:X2}",
                                     clr.A, clr.R, clr.G, clr.B),
                FontSize = 18
            };
            vertStackPanel.Children.Add(txtblkRgb);

            StackPanel horzStackPanel = new StackPanel
            {
                Orientation = Orientation.Horizontal
            };

            Rectangle rectangle = new Rectangle
            {
                Width = 72,
                Height = 72,
                Fill = new SolidColorBrush(clr),
                Margin = new Thickness(6)
            };

            horzStackPanel.Children.Add(rectangle);
            horzStackPanel.Children.Add(vertStackPanel);
            stackPanel.Children.Add(horzStackPanel);
        }
    }
}
```

现在，这段代码本身并没有什么真正的问题，只是有很多更好的做法，而我所说的“更好”并不是指更快或更高效，而是指更简洁、更优雅——最重要的是——更易于维护和修改。

让我们来看看更好的解决方案，但同时要意识到，我不会在未来的一章之前完成这个示例，在那里你将看到不仅更好的做法，而且最好的做法。

改进这个程序的关键是将那些颜色项目——嵌套的StackPanel、TextBlock和Rectangle——用XAML来表达。乍一看，这似乎不可能。我们不能把这个XAML放在BlankPage.xaml文件中，因为除非我们实际粘贴141份副本，否则无法告诉XAML制作141个该项目的实例，而且我猜我们都同意那将是最糟糕的做法。

ColorList2程序展示了如何做到这一点。创建项目后，我在解决方案资源管理器中右键单击项目名称，选择“添加新建项”。在“添加新建项”对话框中，我选择了“用户控件”，并将其命名为ColorItem.xaml。此过程会创建一对文件：

ColorItem.xaml附带一个代码隐藏文件ColorItem.xaml.cs。

Visual Studio创建的ColorItem.xaml.cs文件在ColorList2命名空间中定义了一个从UserControl派生的ColorItem类：

```csharp
namespace ColorList2
{
    public sealed partial class ColorItem : UserControl
    {
        public ColorItem()
        {
            this.InitializeComponent();
        }
    }
}
```

Visual Studio创建的ColorItem.xaml文件用XAML表达了相同的内容：

```xml
<UserControl
    x:Class="ColorList2.ColorItem"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:ColorList2"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300"
    d:DesignWidth="400">
    <Grid>
    </Grid>
</UserControl>
```

你实际上之前已经见过UserControl类了，因为Page派生自UserControl。这里的“用户”指的不是你的应用程序的最终用户，而是你，程序员。从UserControl派生是你（程序员）创建自定义控件的最简单方法，因为你可以在这个XAML文件中定义控件的可视效果。UserControl定义了一个名为Content的属性，这也是该类的内容属性，因此你在UserControl标签内添加的任何内容都会设置为这个Content属性。

不要担心ColorItem.xaml文件中的d:DesignHeight和d:DesignWidth属性。那些是用于Microsoft Expression Blend的。此控件的实际大小取决于其内容。

下一步是在此ColorItem.xaml文件中定义颜色项目的可视效果：

项目 ColorList2 | 文件：ColorItem.xaml（摘录）

```xml
<UserControl
    x:Class="ColorList2.ColorItem" ... >
    <Grid>
        <StackPanel Orientation="Horizontal">
            <Rectangle Name="rectangle"
                       Width="72"
                       Height="72"
                       Margin="6" />
            <StackPanel VerticalAlignment="Center">
                <TextBlock Name="txtblkName"
                           FontSize="24" />
                <TextBlock Name="txtblkRgb"
                           FontSize="18" />
            </StackPanel>
        </StackPanel>
    </Grid>
</UserControl>
```

它与ColorList1中在代码中定义的相同元素层次结构，但现在实际上很容易读取。Rectangle和两个TextBlock元素都有名称，因此可以在代码隐藏文件中引用它们：

项目：ColorList1 | 文件：ColorItem.xaml.cs（摘录）

```csharp
public sealed partial class ColorItem : UserControl
{
    public ColorItem(string name, Color clr)
    {
        this.InitializeComponent();

        rectangle.Fill = new SolidColorBrush(clr);
        txtblkName.Text = name;
        txtblkRgb.Text = String.Format("{0:X2}-{1:X2}-{2:X2}-{3:X2}",
                                        clr.A, clr.R, clr.G, clr.B);
    }
}
```

代码隐藏文件定义了一个接受颜色名称和Color值作为参数的构造函数。它使用这些参数来设置Rectangle和两个TextBlock元素的相应属性。

让我警告你，在UserControl派生类中定义参数化构造函数是非常不寻常的。一个好得多的方法是改为定义属性，但我现在不想这样做，因为这些属性实际上应该是依赖属性，而这目前太复杂了。

如果没有无参数构造函数，这个ColorItem类就无法在XAML中实例化。但对于这个程序来说没关系，因为我不会尝试在XAML中实例化它。ColorList2项目的BlankPage.xaml文件与ColorList1的看起来相同。不同之处在于代码隐藏文件的简洁性：

项目：ColorList2 | 文件：BlankPage.xaml.cs（摘录）

```csharp
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        IEnumerable<PropertyInfo> properties = typeof(Colors).GetTypeInfo().DeclaredProperties;

        foreach (PropertyInfo property in properties)
        {
            Color clr = (Color)property.GetValue(null);
            ColorItem clrItem = new ColorItem(property.Name, clr);
            stackPanel.Children.Add(clrItem);
        }
    }
}
```

每个ColorItem都使用名称和Color进行实例化，然后添加到StackPanel中。

## 创建Windows运行时库

让我们创建这个程序的另一个版本，但这次ColorItem类将位于一个可以与其他项目共享的库中。

你可以创建一个仅包含库项目的Visual Studio解决方案，但对于新库来说，这样做很少见。在开发库中的代码时，你想对其进行测试，在同一个解决方案中拥有一个应用程序项目对此很有帮助。通常的做法是与应用程序一起开发库，然后在需要时稍后共享这些库。

所以让我们创建一个名为ColorList3的新应用程序项目。在解决方案资源管理器中，通过右键单击解决方案名称并选择“添加新建项目”将库项目添加到解决方案中。（或者从“文件”菜单中选择“添加新建项目”。）在“添加新建项目”对话框中，左侧选择Visual C#和Windows Metro风格，在可用模板中选择类库。

通常，库有一个由句点分隔的多级名称。这个名称也成为该项目的默认命名空间。库名称通常以公司名称（或其等价物）开头，因此对于此示例，我选择了库名称Petzold.Windows8.Controls。

在新库中，Visual Studio会自动创建一个名为Class1.cs的文件，但你可以将其删除。现在右键单击库项目并选择“添加新建项”，在“添加新建项”对话框中，选择“用户控件”并将其命名为ColorItem。我决定将此ColorItem的可视效果稍微增强，超出你之前见过的那个：

解决方案：ColorList3 | 项目：Petzold.Windows8.Controls | 文件：ColorItem.xaml（摘录）

```xml
<UserControl ... >
    <Grid>
        <Border BorderBrush="{StaticResource ApplicationTextBrush}"
                BorderThickness="1"
                Width="336"
                Margin="6">
