

ColorItem.xaml 附带一个代码隐藏文件 ColorItem.xaml.cs。

Visual Studio 创建的 ColorItem.xaml.cs 文件在 ColorList2 命名空间中定义了一个从 UserControl 派生的 ColorItem 类：

```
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

Visual Studio 创建的 ColorItem.xaml 文件在 XAML 中表达了相同的内容：

```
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

你实际上之前已经见过 UserControl 类了，因为 Page 派生自 UserControl。这里的“用户”指的不是你的应用程序的最终用户，而是你，程序员。从 UserControl 派生是你（程序员）创建自定义控件的最简单方法，因为你可以在这个 XAML 文件中定义控件的可视效果。UserControl 定义了一个名为 Content 的属性，这也是该类的内容属性，因此你在 UserControl 标签内添加的任何内容都会设置到这个 Content 属性。

不用担心 ColorItem.xaml 文件中的 d:DesignHeight 和 d:DesignWidth 属性。它们是用于 Microsoft Expression Blend 的。这个控件的实际大小取决于其内容。

下一步是在这个 ColorItem.xaml 文件中定义颜色项的可视效果：

项目 ColorList2 | 文件：ColorItem.xaml（摘录）

```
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
        </Grid>
    </UserControl>
```

它与 ColorList1 中在代码中定义的相同元素层次结构，但现在实际上很容易读取。Rectangle 和两个 TextBlock 元素都有名称，因此可以在代码隐藏文件中引用它们：

项目：ColorList2 | 文件：ColorItem.xaml.cs（摘录）

```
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

代码隐藏文件定义了一个接受颜色名称和 Color 值作为参数的构造函数。它使用这些参数来设置 Rectangle 和两个 TextBlock 元素的相应属性。

让我提醒你，在 UserControl 派生类中定义带参数的构造函数是非常不寻常的。更好的方法是定义属性，但我现在不想这样做，因为这些属性实际上应该是依赖属性，而这目前太复杂了。

没有无参数构造函数，这个 ColorItem 类无法在 XAML 中实例化。但对于这个程序来说没关系，因为我不会尝试在 XAML 中实例化它。ColorList2 项目的 BlankPage.xaml 文件与 ColorList1 中的看起来相同。不同之处在于代码隐藏文件的简单性：

项目：ColorList2 | 文件：BlankPage.xaml.cs（摘录）

```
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

每个 ColorItem 都使用名称和 Color 实例化，然后添加到 StackPanel。

## 创建 Windows 运行时库

让我们创建这个程序的另一个版本，但这次 ColorItem 类将位于可以与其他项目共享的库中。

你可以创建仅包含库项目的 Visual Studio 解决方案，但对于新库来说，这样做很少见。在开发库中的代码时，你想要测试它，在同一个解决方案中拥有一个应用程序项目对此很有帮助。更常见的做法是与应用程序一起开发库，然后在需要时稍后共享这些库。

所以让我们创建一个名为 ColorList3 的新应用程序项目。在解决方案资源管理器中，右键单击解决方案名称并选择添加新项目，将库项目添加到解决方案中。（或者从文件菜单中选择添加新项目。）在添加新项目对话框中，左侧选择 Visual C# 和 Windows Metro 风格，并在可用模板中选择类库。

通常，库有一个由句点分隔的多级名称。这个名称也成为该项目的默认命名空间。库名通常以公司名称（或其等价物）开头，因此在这个示例中，我选择了库名 Petzold.Windows8.Controls。

在新库中，Visual Studio 会自动创建一个名为 Class1.cs 的文件，但你可以删除它。现在右键单击库项目，选择添加新项，在添加新项对话框中，选择用户控件并将其命名为 ColorItem。我决定将这个 ColorItem 的可视效果稍微增强，超出你之前见过的那个：

解决方案：ColorList3 | 项目：Petzold.Windows8.Controls | 文件：ColorItem.xaml（摘录）

```
<UserControl ... >
    <Grid>
        <Border BorderBrush="{StaticResource ApplicationTextBrush}"
                BorderThickness="1"
                Width="336"
                Margin="6">
            <StackPanel Orientation="Horizontal">
                <Rectangle Name="Rectangle"
                    Width="72"
                    Height="72"
                    Margin="6" />
                <StackPanel VerticalAlignment="Center">
                    <TextBlock Name="txtBlkName"
                        FontSize="24" />
                    <TextBlock Name="txtBlkRgb"
                        FontSize="18" />
                </StackPanel>
            </StackPanel>
        </Border>
    </Grid>
</UserControl>
```

请注意，我给它添加了一个带有显式 Width 属性和 Margin 的 Border。我根据最长的颜色名称（LightGoldenrodYellow）经验性地选择了这个宽度。还请注意，BorderBrush 设置为一个预定义标识符，在浅色主题下为黑色，在深色主题下为白色。主题是在应用程序上设置而不是在库上——事实上，库没有用于设置主题的 App 类——因此此画笔将基于使用 ColorItem 的应用程序的主题。

我们仍然没有触及 ColorList3 应用程序项目。尽管它们在同一个解决方案中，但这个应用程序项目需要对库的引用，因此右键单击 ColorList3 项目下的引用项并选择添加引用。在引用管理器对话框中，左侧选择解决方案（表示你想要同一解决方案中的程序集），单击 Petzold.Windows8.Controls，然后单击确定。

将这两个项目放在同一个解决方案中有一个明显的优势：每当你生成 ColorList3 时，如果 Petzold.Windows8.Controls 库不是最新的，Visual Studio 也会重新生成它。

ColorList3 中的 BlankPage.xaml 文件与前两个项目中的相同。代码隐藏文件需要针对库的 using 指令，但除此之外它与 ColorList2 相同：

项目：ColorList3 | 文件：BlankPage.xaml.cs

```
using System.Collections.Generic;
using System.Reflection;
using Windows.UI;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media;
using Petzold.Windows8.Controls;

namespace ColorList3
{
    public sealed partial class BlankPage : Page
    {
        public BlankPage()
        {
            this.InitializeComponent();
        }
    }
}
```

