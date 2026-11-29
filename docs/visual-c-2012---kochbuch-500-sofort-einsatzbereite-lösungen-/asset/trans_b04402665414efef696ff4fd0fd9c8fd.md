

当我们调用 OpenFile 方法时，对话框也会直接返回一个 System.IO.Stream：

```csharp
using (StreamWriter writer = new StreamWriter(dlg.OpenFile()))
{

}
```

使用老派的 StreamWriter 应该是众所周知的：

```csharp
for (int i = 0; i < 100; i++)
{
    writer.WriteLine("Zeile " + i.ToString());
    writer.Close();
}
}
```

## 备注

上述对话框显示必须是用户操作（例如按钮单击）的结果。例如，如果从页面的 Loaded 事件调用该例程，将触发错误：

```csharp
private void UserControl_Loaded(object sender, RoutedEventArgs e)
{
    SaveFileDialog dlg = new SaveFileDialog();
    if (dlg.ShowDialog() == true)
    {
        using (StreamWriter writer = ...
        for (int i = 0; i < 100; i++)
        {
            writer.WriteLine("Zeile " + i.ToString());
            writer.Close();
        }
    }
}
```

> 故障排除提示：部署 Office 解决方案时，请确保包含所有必需的安全... 如果实现自定义安全策略的程序集引用其他程序集，则必须使用从所需权限获得的证书。

注意：或者，您也可以使用完全信任应用程序访问所有用户目录。

## Windows 应用商店应用

注意：如果在以下章节中提到“应用”，指的是“Windows 应用商店应用”，而传统应用程序（Windows Forms/WPF）我们仍将称之为“应用程序”或“应用”。

## R146 了解并更改应用结构

那些已经查看过 App.xaml.cs 文件的人，也会以 OnLaunched 方法的形式找到应用的“主程序”：

```csharp
protected override void OnLaunched(LaunchActivatedEventArgs args)
{
    Frame rootFrame = Window.Current.Content as Frame;

    if (rootFrame == null)
    {
        rootFrame = new Frame();

        if (args.PreviousExecutionState == ApplicationExecutionState.Terminated)
        {
            Window.Current.Content = rootFrame;
        }

        if (rootFrame.Content == null)
        {
            if (!rootFrame.Navigate(typeof(MainPage), args.Arguments))
                throw new Exception("Failed to create initial page");
        }

        Window.Current.Activate();
    }
...
```

此时，WPF 程序员可能会感到困惑，因为在可见页面之间插入了多个层。具体发生以下情况：

- 1. 将检索现有的 Frame 对象或创建一个新对象。
- 2. 将 Frame 对象作为内容分配给静态 Window 类。
- 3. 将 MainPage 类分配给 Frame。
- 4. 激活 Window，即将其置于前台并显示。

这种“倒立”的原因：

- 每个 WinRT 应用程序只能包含一个 Window（即上述静态类）！这相当于全屏查看的 Web 浏览器。
- 但是，此窗口中应显示变化的内容。这些是 Pages，类似于 Web 浏览器中的页面。
- Frame 负责 Pages 之间的组织（过渡、导航），类似于 Web 浏览器的导航按钮。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_443_0.png)

尽管这种结构很美妙——在 Frame 内可以随时更换页面——但有时我们不仅想更换整个页面，还想提供一些跨页面的控件。突出的例子就是 MediaElement。如果将其添加到某个页面中，而用户导航到另一个页面，媒体播放也会结束，因为 MediaElement 实例绑定到该页面。此时，我们希望拥有一个更灵活的应用结构。

在我们的示例中，我们希望在运行时打破上述结构，并用以下结构替换它：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_444_0.png)

与其直接在 Window 中放置一个 Frame，不如先插入一个 StackPanel（一个 Window 只能包含一个元素）。我们用一个 Button、一个 UserControl 和我们已熟知的 Frame 填充这个 StackPanel。此更改的优点是：我们可以像往常一样使用 Navigate 方法进行页面间导航，同时 StackPanel 内的其他控件不会受页面切换的影响（上图中所有高亮显示的元素同时可见）。

### 界面

创建一个新应用，并向其中添加另一个页面（BlankPage1）以及一个用户控件（MyUserControl1）。

向 MainPage.xaml 添加以下行：

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundThemeBrush}">
    <StackPanel Orientation="Vertical" Margin="100">
        <TextBlock Style="{StaticResource PageHeaderTextStyle}">MainPage</TextBlock>
        <Button Click="Button_Click_1" Content="Windowinhalt tauschen"/>
        <Button Click="Button_Click_2" Content="Windowinhalt ersetzen"/>
        <Button Click="Button_Click_3" Content="Navigiere zu BlankPage1"/>
    </StackPanel>
</Grid>
```

向用户控件中仅添加一些按钮，但我们让这些按钮不具备功能。

### 源代码

在 MainPage.xaml.cs 中，我们为三个按钮分配以下任务：

首先是最复杂的操作，即更改应用结构：

```csharp
private void Button_Click_1(object sender, RoutedEventArgs e)
{
```

我们创建一个新的 Frame

```csharp
Frame frm = new Frame();
```

并将其分配给 MainPage 以进行显示（该实例由 Frame 类本身形成）：

```csharp
frm.Navigate(typeof(MainPage));
```

以下按钮将保持中央可见，并负责直接退出应用：

```csharp
Button btn = new Button() { Content="Beenden" };
btn.Click += btn_Click;
```

我们创建一个 StackPanel，并用按钮、一个用户控件和已熟知的 Frame 填充它：

```csharp
StackPanel pan = new StackPanel();
pan.Children.Add(btn);
pan.Children.Add(new MyUserControl1());
pan.Children.Add(frm);
```

如承诺的那样，我们现在将 StackPanel 而不是 Frame 分配给中央 Window：

```csharp
Window.Current.Content = pan;
}
```

新退出按钮的事件方法：

```csharp
void btn_Click(object sender, RoutedEventArgs e)
{
    Application.Current.Exit();
}
```

为演示导航功能，我们示例性地显示另一个页面：

```csharp
private void Button_Click_3(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(BlankPage1));
}
```

### 测试

启动应用并单击“交换窗口内容”按钮。随后，屏幕顶部边缘应出现更多按钮。这些按钮来自 StackPanel。现在导航到另一个页面，按钮将保持原位，因为它们不在页面内部。

按钮 Button1 Button2 Button3 Button4 Button5 按钮

MainPage
WindowsStore...
WindowsStore...
Navigatio...

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_446_0.png)

### 注释

- 当然，您也可以直接在 App.xaml.cs 文件中实现此结构，但这样您可以立即看到，即使在运行时也可以对应用进行全面更改。
- 或者，您也可以在普通页面中嵌入一个 Frame 对象。在此 Frame 中，可以通过 Content 属性显示用户控件，或通过 Navigation 方法显示其他页面（子页面的导航现在指向父级 Frame）。

## R147 设置起始页

在许多应用程序中，需要在运行时决定显示哪个窗口或哪个页面。应用程序也不例外。

### 静态更改

基本上，您可以在 App.xaml.cs 文件（即 OnLaunched 方法）中设置应用的起始页：

```csharp
protected override void OnLaunched(LaunchActivatedEventArgs args)
{
    Frame rootFrame = Window.Current.Content as Frame;
```

