

运行时 XAML 文件。这些是 x:Boolean、x:Double、x:Int32、x:String 等数据类型，以及 x:Class、x:Name 和 x:Key 特性以及 x:Null 标记扩展。我未提及的唯一一个是 x:Uid，它必须设置为应用程序范围内唯一的字符串，用于引用国际化目的的资源。这将在后面的章节中介绍。

## 第 3 章
### 基本事件处理

前面的章节已经演示了如何在 XAML 或代码中实例化和初始化元素及其他对象。最常见的做法是使用 XAML 定义页面上元素的初始布局和外观，然后在程序运行时从代码更改这些元素的属性。

如你所见，在 XAML 中为元素分配 Name 或 x:Name 会在页面类中定义一个字段，使代码隐藏文件能够轻松访问该元素。这是代码和 XAML 交互的两种主要方式之一。第二种是通过事件。事件是一种通用机制，允许一个对象向其他对象传达感兴趣的信息。据说事件由第一个对象“触发”，由另一个对象“处理”。在 Windows 运行时中，事件的一个重要应用是指示来自触摸、鼠标、触控笔或键盘的用户输入存在。

初始化后，Windows 运行时程序通常在内存中处于休眠状态，等待有趣的事情发生。此后程序所做的几乎所有事情都是对事件的响应，因此事件处理的工作将占据本书其余部分的大部分篇幅。

### Tapped 事件

UIElement 类定义了所有基本的用户输入事件。这些包括以 Pointer 一词开头的八个事件，用于整合来自触摸、鼠标和触控笔的输入；以 Manipulation 一词开头的五个事件，用于组合来自多个手指的输入；两个用于键盘输入的 Key 事件；以及名为 Tapped、DoubleTapped、RightTapped 和 Holding 的更高级别事件。（不，RightTapped 事件不是由你右手的手指生成的；它主要用于注册鼠标右键单击，但你可以通过按住手指片刻然后抬起来模拟右击，该手势也会生成 Holding 事件。由你的应用程序决定如何处理这些事件。）

对这些用户输入事件的完整探讨将留待未来的章节。目前，让我们将 Tapped 作为一个简单的代表性事件来关注。派生自 UIElement 的事件会触发 Tapped 事件，以指示用户已用手指短暂触摸了元素，或用鼠标单击了它，或用触控笔点了一下它。要符合 Tapped 事件的条件，手指（或鼠标或触控笔）不能移动太多，并且必须在短时间内释放。

所有用户输入事件都有类似的模式。UIElement 定义 Tapped 事件如下：

```
public event TappedEventHandler Tapped;
```

TappedEventHandler 在 Windows.UI.Xaml.Input 命名空间中定义。它是一个委托类型，用于定义事件处理程序的签名：
public delegate void TappedEventHandler(object sender, TappedRoutedEventArgs e);

在事件处理程序中，第一个参数指示事件的源（始终是派生自 UIElement 的类的实例），第二个参数提供特定于 Tapped 事件的属性和方法。

TapTextBlock 程序的 XAML 文件定义了一个带有 Name 特性的 TextBlock，以及 Tapped 事件的处理程序：

```
Project: TapTextBlock File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
        Text="Tap Text!"
        FontSize="96"
        HorizontalAlignment="Center"
        VerticalAlignment="Center"
        Tapped="txtblk_Tapped_1" />
</Grid>
```

在 XAML 中键入 TextBlock 特性时，IntelliSense 会推荐事件和属性。这些通过小图标区分：扳手图标表示属性，闪电图标表示事件。（你还会看到一些带有花括号对的项。这些是附加属性，我将在第 4 章“使用面板进行演示”中介绍。）如果你允许，IntelliSense 还会为事件处理程序推荐一个名称，我让它选择了这个名称。仅根据 XAML 语法，你确实无法判断哪些特性是属性，哪些是事件。

实际的事件处理程序在代码隐藏文件中实现。如果你允许 Visual Studio 为你选择处理程序名称，你会发现 Visual Studio 还在 BlankPage.xaml.cs 文件中创建了一个事件处理程序框架：

```
private void txtblk_Tapped_1(object sender, TappedRoutedEventArgs e)
{
}
```

当用户轻触 TextBlock 时，将调用此方法。在未来的项目中，我会更改事件处理程序的名称，使其更符合我的喜好。我会删除 private 关键字（因为这是默认值），我会更改名称以消除下划线并用 On 一词作为前缀（例如 OnTextBlockTapped），并将参数名称 e 改为 args。理论上，你应该能够在代码文件中重命名方法，然后单击一个全局重命名图标来同时重命名 XAML 文件中的方法，但这似乎在当前版本的 Visual Studio 中无法正常工作。

对于此示例程序，我决定通过将 TextBlock 设置为随机颜色来响应轻触。为准备这项工作，我定义了一个 Random 对象的字段和一个用于红、绿、蓝字节的字节数组：

```
Project: TapTextBlock | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    Random rand = new Random();
    byte[] rgb = new byte[3];

    public BlankPage()
    {
        this.InitializeComponent();
    }

    private void txtblk_Tapped_1(object sender, TappedRoutedEventArgs e)
    {
        rand.NextBytes(rgb);
        Color clr = Color.FromArgb(255, rgb[0], rgb[1], rgb[2]);
        txtblk.Foreground = new SolidColorBrush(clr);
    }
}
```

我已删除 OnNavigatedTo 方法，因为此处未使用它。在 Tapped 事件处理程序中，Random 对象的 NextBytes 方法获取三个随机字节，并使用这些字节通过静态 Color.FromArgb 方法构造 Color 值。处理程序最后将 TextBlock 的 Foreground 属性设置为基于该 Color 值的 SolidColorBrush。

运行此程序时，你可以用手指、鼠标或触控笔轻触 TextBlock，它将变为随机颜色。如果你在 TextBlock 外部的屏幕区域轻触，则不会发生任何情况。如果你使用鼠标或触控笔，可能会注意到你不需要轻触构成字母的实际笔画。你可以在笔画之间和内部轻触，TextBlock 仍然会响应。仿佛 TextBlock 有一个不可见的背景，涵盖了字体的完整高度（包括变音符号和下伸字母），情况确实如此。

如果你查看 Visual Studio 生成的 BlankPage.g.cs 文件，你会看到一个 Connect 方法，其中包含将事件处理程序附加到 TextBlock Tapped 事件的代码。你也可以在代码中自行执行此操作。尝试删除 XAML 文件中分配的 Tapped 处理程序，而是在代码隐藏文件的构造函数中附加事件处理程序：

```
public BlankPage()
{
    this.InitializeComponent();
    txtblk.Tapped += txtblk_Tapped_1;
}
```

没有实际区别。

为了使 Tapped 事件正常工作，TextBlock 的几个属性需要设置正确。IsHitTestVisible 和 IsTabEnabled 属性都必须设置为默认值 true。Visibility 属性必须设置为默认值 Visibility.Visible。如果设置为 Visibility.Collapsed，TextBlock 将完全不可见，也不会响应用户输入。

txtblk_Tapped_1 事件处理程序的第一个参数是发送事件的元素，在 this

