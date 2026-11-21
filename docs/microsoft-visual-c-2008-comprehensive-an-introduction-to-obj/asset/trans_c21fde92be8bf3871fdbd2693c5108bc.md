

## WORKING WITH WRAPPANEL LAYOUT

当您使用 WrapPanel 时，子元素会沿着面板表面从左到右按行排列，只要它们能放得下。当某个子元素放不下时，其位置会换行到下一行。图 18-37 显示了一个宽度为 150 且包含五个按钮的 WrapPanel 的定义。前两行每行只能放下两个按钮，因此换行将这五个按钮放置在三行中。图 18-38 显示了输出。由于 WrapPanel 的背景颜色与 Window 颜色不同，您可以看到按钮对象在 WrapPanel 上的位置。

```
<WrapPanel Background="Red" Width="150" Height="100">
    <Button>Button 1</Button>
    <Button>Button 2</Button>
    <Button>This is Button 3</Button>
    <Button>Button 4</Button>
    <Button>Button 5</Button>
</WrapPanel>
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_855_0.png)

图 18-37 创建图 18-38 中 WrapPanel 的代码

图 18-38 由图 18-37 中的代码创建的 WrapPanel

## NESTING LAYOUTS

您可以通过在布局中嵌套其他布局来创建无数种布局可能性。例如，图 18-39 包含一个具有三行三列的 Grid 的代码。网格中单元格 0, 0 包含一个嵌套 Grid，该嵌套 Grid 也有三行三列，还有一个填充内部网格第 1 行第 0 列的椭圆。主 Grid 面板的第 0 行第 1 列包含一个 StackPanel，其中堆叠了三个椭圆。主网格的第 0 行第 1 列和第 1 行第 0 列仅包含椭圆。第 1 行第 1 列包含一个带蓝色背景的 WrapPanel，其中存储的四个白色椭圆水平排列并允许换行。图 18-40 显示了代码的执行结果。在图中，每个主要组件定义的开头部分被着色。

```
<Grid ShowGridLines="True">
<Grid.RowDefinitions>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition></ColumnDefinition>
<ColumnDefinition></ColumnDefinition>
<ColumnDefinition></ColumnDefinition>
</Grid.ColumnDefinitions>
<Grid Grid.Row="0" Grid.Column="0">
<Grid.RowDefinitions>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition></ColumnDefinition>
<ColumnDefinition></ColumnDefinition>
<ColumnDefinition></ColumnDefinition>
</Grid.ColumnDefinitions>
<Ellipse Grid.Row="1" Grid.Column="0" Fill="Blue"/>
</Grid>
<StackPanel Grid.Row="0" Grid.Column="1">
<Ellipse Width="30" Height="30" Fill="Black"/>
<Ellipse Width="30" Height="30" Fill="Black"/>
<Ellipse Width="30" Height="30" Fill="Black"/>
</StackPanel>
<Ellipse Grid.Row="0" Grid.Column="2" Fill="Blue"/>
<Ellipse Grid.Row="1" Grid.Column="0" Fill="Blue"/>
<WrapPanel Grid.Row="1" Grid.Column="1" Background="Blue">
<Ellipse Width="30" Height="30" Fill="White"/>
<Ellipse Width="30" Height="30" Fill="White"/>
<Ellipse Width="30" Height="30" Fill="White"/>
<Ellipse Width="30" Height="30" Fill="White"/>
</WrapPanel>
</Grid>
```

外部 Grid 的定义从此处开始。

此处（及接下来的 12 行）定义了嵌套在外部网格第 0 行第 0 列的 Grid。

此处定义了嵌套在外部 Grid 第 0 行第 1 列的 StackPanel。

这两个椭圆占据外部 Grid 的第 0 行第 2 列和第 1 行第 0 列。

此处定义了嵌套在外部 Grid 第 1 行第 1 列的 WrapPanel。

图 18-39 创建图 18-40 中嵌套布局的 XAML 代码

![](img/eb7f478c8faf5839c481ed4df6f56c8b_857_0.png)

图 18-40 由图 18-39 中的代码创建的嵌套布局

图 18-39 中的代码较长，您可能需要花几分钟时间来验证您是否理解图 18-40 中网格的每个部分为何呈现当前外观。本节讨论的每个布局都有更多选项，还有更多布局可用，因此您创建的组合可以满足您开发的几乎任何应用程序的需求。

## »TWO TRUTHS AND A LIE: UNDERSTANDING LAYOUTS

- 1. Panel 是 WPF 中所有提供布局支持的元素的基类。
- 2. DockPanel 是一个 Panel，允许您垂直或水平地相对于其他元素排列子元素。
- 3. StackPanel 是一个 Panel，它按从左到右的顺序定位子元素，在必要时将内容换行到下一行。

## SHAPE EVENTS

在 WPF 中，Shapes 是活动对象；也就是说，它们的行为很像控件。例如，您可以使形状响应鼠标单击和键盘命令等事件。请参考图 18-41 中的 XAML 代码。它在网格上定义了一个小的 BlueViolet 椭圆。添加了两个新属性——MouseEnter 和 MouseLeave 事件。每个事件都与一个处理程序方法相关联。

```
<Grid Name="aGrid">
    <Ellipse
        Name="anEllipse"
        Fill="BlueViolet"
        Height="50"
        Width="50"
        MouseEnter="anEllipse_MouseEnter"
        MouseLeave="anEllipse_MouseLeave">
    </Ellipse>
</Grid>
```

图 18-41 创建与两个事件关联的椭圆的代码

注意 在 Visual Studio 中，当您编写 XAML 代码并键入 MouseEnter 时，下拉菜单会提供 <New Event Handler>。当您单击该选项时，事件处理方法会自动为您命名，并且方法的标头和花括号会放置在 C# 代码中。

图 18-42 包含与图 18-41 中的 XAML 代码配合并支持它的 C# 代码。Window1 类中添加了两个方法。anEllipse_MouseEnter() 方法增大椭圆的大小。anEllipse_MouseLeave() 方法减小椭圆的大小。图 18-43 显示了程序的运行情况。当程序启动时，椭圆很小，但每次用户的鼠标进入椭圆覆盖的区域时，它都会变大。

```
public partial class Window1 : Window
{
    public Window1()
    {
        InitializeComponent();
    }
    private void anEllipse_MouseEnter(object sender, MouseEventArgs e)
    {
        anEllipse.Height = 200;
        anEllipse.Width = 200;
    }
    private void anEllipse_MouseLeave(object sender, MouseEventArgs e)
    {
        anEllipse.Height = 30;
        anEllipse.Width = 30;
    }
}
```

图 18-42 为椭圆的事件提供操作的 C# 代码

注意 包含图 18-41 和 18-42 中代码的项目存储在您的学生磁盘上，名为 EllipseActionDemo。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_859_0.png)

除了 MouseEnter 和 MouseLeave，您还可以添加到 XAML 代码中的其他鼠标事件包括 MouseDown、MouseLeftButtonDown、MouseLeftButtonUp、MouseMove、MouseRightButtonDown、MouseRightButtonUp、MouseUp 和 MouseWheel。键盘事件包括 KeyDown 和 KeyUp。

## TWO TRUTHS AND A LIE: Shape EVENTS

- 1. 在 WPF 中，形状是静态对象，当您将它们与控件关联时，可以使其响应鼠标和键盘事件。
- 2. 您可以添加到 XAML 代码中的鼠标事件包括 MouseDown 和 MouseMove。
- 3. 您可以添加到 XAML 代码中的键盘事件包括 KeyDown 和 KeyUp。
- *此陈述为假！在 WPF 中，Shapes 是活动对象，可响应鼠标和键盘事件*

## CREATING ANIMATION

动画是通过循环播放一系列图像（每个图像与前一个略有不同）所创造的一种错觉。例如，制作动画电影的艺术家会绘制许多图像，每个图像与前一个略有不同，并快速连续显示它们，以产生运动的错觉。同样，使用较旧的编程语言时，如果您想实现动画，需要创建一系列图像并按顺序显示它们。WPF 提供了工具，可帮助您计时动画图像从原始外观到最终外观的过渡，而无需创建介于两者之间的每个图像。

