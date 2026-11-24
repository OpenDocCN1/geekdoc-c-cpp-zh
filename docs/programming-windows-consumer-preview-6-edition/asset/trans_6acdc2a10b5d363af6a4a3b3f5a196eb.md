

IEnumerable<PropertyInfo> properties =
    typeof(Colors).GetTypeInfo().DeclaredProperties;

foreach (PropertyInfo property in properties)
{
    Color clr = (Color)property.GetValue(null);
    ColorItem clrItem = new ColorItem(property.Name, clr);
    stackPanel.Children.Add(clrItem);
}
}
}

结果如下：

![](img/6954614f8f991964a7238f0df4510617_139_0.png)

## 包装替代方案

现在让我们在另一个项目中使用该库。有三种方法可以做到这一点

- 方法 1：将新应用程序项目添加到与现有库相同的解决方案中：在本示例中为 ColorList3 解决方案。这是最简单的方法，如果两个应用程序之间存在某种关联，这当然是合理的。

相反，我将使用另外两种方法中的一种。这两种方法都涉及创建一个新的解决方案和应用程序项目，我将其命名为 ColorWrap。该项目需要引用 Petzold.Windows8.Control 库。

- 方法 2：在 ColorWrap 项目中右键单击“引用”项，然后选择“添加引用”。在引用管理器的左侧列中，选择“浏览”，然后单击右下角的“浏览”按钮。这样您就可以浏览到 Petzold.Windows8.Controls.dll 文件所在的目录位置（即 ColorList3 解决方案中 Petzold.Windows8.Controls 项目的 bin/Debug 目录），并选择该 DLL。

这种方法的缺点在于，您假设库已经完成且无需进行任何更改。您引用的是 DLL 而不是带有源代码的项目。然而，根据我的经验，这种方法的真正重大缺点是，当涉及 XAML 文件时，它与当前版本的 Windows 8 配合使用并不完全正常。

这就留给我们：

- 方法 3：在 ColorWrap 解决方案中，右键单击解决方案名称，然后选择“添加现有项目”。您要添加的现有项目是该库。在“添加现有项目”对话框中，导航到 Petzold.Windows8.Controls.csproj 文件。这是 Visual Studio 在 ColorList3 解决方案中维护的 C# 项目文件。选择该库项目不会被复制！相反，只会创建对该库项目的引用。无论如何，Visual Studio 仍然可以确定库是否需要重新生成，并在必要时执行该重新生成。

现在 Petzold.Windows8.Controls 项目是 ColorWrap 解决方案的一部分，但 ColorWrap 应用程序项目仍然需要对该库的引用。在 ColorWrap 项目下右键单击“引用”部分，并从解决方案中选择该库，就像在 ColorList3 中所做的那样。

可能您正在运行两个 Visual Studio 实例，也许分别加载了 ColorList3 和 ColorWrap 解决方案，两者都允许您对 Petzold.Windows8.Controls 库进行更改。只要在更改后保存或编译，这通常没问题。如果同一文件在两个 Visual Studio 实例中都打开，并且您对该文件进行了更改，那么当该文件保存到磁盘时，另一个 Visual Studio 实例会通知您有更改。

在完成这些初步工作后，让我们专注于 ColorWrap 程序，它演示了如何使用 VariableSizedWrapGrid 面板显示这些颜色。尽管这个面板的名字是这样，但它实际上希望所有项目的大小都相同，这就是为什么我在 ColorItem 的 Border 中添加了显式 Width 的原因。

与 StackPanel 类似，VariableSizedWrapGrid 有一个 Orientation 属性，默认值为 Vertical。Children 集合中的第一个项目显示在一列中。区别在于 VariableSizedWrapGrid 将使用多个列，就像 Windows 8 开始屏幕一样。这意味着默认的 VariableSizedWrapGrid 必须水平滚动，因此必须相应地设置 ScrollViewer 属性。

这是 XAML 文件：

```
Project: ColorWrap | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <ScrollViewer HorizontalScrollBarVisibility="Visible"
                  VerticalScrollBarVisibility="Disabled">
        <VariableSizedWrapGrid Name="wrapPanel" />
    </ScrollViewer>
</Grid>
```

代码隐藏文件与之前的程序类似，只不过现在它将项目放入 wrapPanel 中：

```
Project: ColorWrap | File: BlankPage.xaml.cs (excerpt)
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
            wrapPanel.Children.Add(clrItem);
        }
    }
}
```

效果如下：

![](img/6954614f8f991964a7238f0df4510617_141_0.png)

## 画布和附加属性

本章将讨论的最后一个 Panel 派生类是 Canvas。从某种意义上说，Canvas 是最“传统”的面板类型，因为它允许您将元素定位在精确的像素位置。

但是，如果您搜遍了 UIElement 和 FrameworkElement 定义的属性，试图查找 Location、Position、X 或 Y，您将一无所获。这样的属性不存在，因为它不具备广义适用性。我们迄今为止在定位元素时无需指定像素位置就已经做得很好，只有当元素是 Canvas 的子元素时才需要一个。

出于这个原因，Canvas 本身定义了用于相对于自身定位元素的属性。这些属性是一种非常特殊的属性类型，称为附加属性，是依赖属性的一个子集。由一个类（本示例中的 Canvas）定义的附加属性实际上是设置在其他类的实例上的（在此例中为 Canvas 的子元素）。设置附加属性的对象不需要知道该属性的作用或其来源。

让我们看看这是如何工作的。TextOnCanvas 项目有一个 XAML 文件，其中在标准 Grid 内包含一个 Canvas。（您也可以将 Grid 替换为 Canvas。）Canvas 包含三个

项目：TextOnCanvas | 文件：BlankPage.xaml（摘录）

```
<Page
  x:Class="TextOnCanvas.BlankPage"
  FontSize="48">
  <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Canvas>
      <TextBlock Text="Text on Canvas at (0, 0)"
                 Canvas.Left="0"
                 Canvas.Top="0" />
      <TextBlock Text="Text on Canvas at (200, 100)"
                 Canvas.Left="200"
                 Canvas.Top="100" />
      <TextBlock Text="Text on Canvas at (400, 200)"
                 Canvas.Left="400"
                 Canvas.Top="200" />
    </Canvas>
  </Grid>
</Page>
```

这是（相当平淡无奇的）结果：

![](img/6954614f8f991964a7238f0df4510617_143_0.png)

再看一遍该标记，并特别注意这种奇怪的语法：

```
<TextBlock Text="Text on Canvas at (200, 100)"
Canvas.Left="200"
Canvas.Top="100" />
```

从名称来看，Canvas.Left 和 Canvas.Top 属性似乎由 Canvas 类定义，但它们却是设置在 Canvas 的子元素上以指示其位置。带有类名和属性名这样的属性始终是附加属性。

有趣的是，Canvas 实际上并不定义名为 Left 和 Top 的属性！它定义了名称相似但并不完全相同的属性和方法。

通过检查这些附加属性在代码中是如何设置的，它们的性质可能会变得稍微清晰一些。TapAndShowPoint 程序的 XAML 文件在标准 Grid 中仅包含一个命名的 Canvas：

项目：TapAndShowPoint | 文件：BlankPage.xaml（摘录）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Canvas Name="canvas" />
</Grid>
```

其他所有内容都是代码隐藏文件的责任。它重写 OnTapped 方法来创建一个点（实际上是一个 Ellipse 元素）和一个 TextBlock，并将两者都添加到 Canvas 中屏幕被点击的位置：

项目：TapAndShowPoint | 文件：BlankPage.xaml.cs（摘录）

```
public sealed partial class BlankPage : Page
{
public BlankPage()
{
this.InitializeComponent();
}
```
