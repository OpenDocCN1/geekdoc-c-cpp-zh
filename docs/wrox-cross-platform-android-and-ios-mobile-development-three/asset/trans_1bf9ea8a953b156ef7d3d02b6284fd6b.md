
## 清单 13-7（续）

```
ContentSizeForViewInPopover = new SizeF(320, 110);
button1.SetTitle("PageSheet", UIControlState.Normal);
button1.Frame = new RectangleF(10, 10, 144, 40);
button1.TouchUpInside += delegate
{
    Console.WriteLine("Button1 touched");
    appd.CustomPopover.Dismiss(true);
};
// ...repeat for two more buttons: button2 and button3...
View.AddSubview(button1);
View.AddSubview(button2);
View.AddSubview(button3);
}
```

请注意，如果保持弹出视图打开更合理（例如用户正在输入多个数据片段，或可以在弹出视图中做出多个选择），则您的代码不必关闭弹出视图。如果用户在弹出视图外触摸，它将自动关闭。图 13-9 展示了弹出视图在屏幕上的显示效果。

![](img/8f0825854326e68f873b72966000c7ec_319_0.png)

## 图 13-9

弹出视图还可以由 UIBarButtonItem 以外的其他控件触发（例如，响应点击图像或其他视图）。您不应调用 UIPopover.PresentFromBarButtonItem() 方法，而是应调用 PresentFromRect，并传入以下参数：

- rect: 弹出视图将在其中起源的视图中的 RectangleF 区域
- view: 包含所指定 rect 的视图
- arrowDirections: 弹出视图可用于显示自身的箭头方向
- animated: 是否对弹出视图的显示进行动画处理，还是立即显示

## 显示模态视图

在早期版本的 iPhone OS 中，模态视图占据窗口的整个可见区域。`UIViewController` 现在具有一个 `ModalPresentationStyle` 属性，允许您选择是填充整个屏幕还是仅填充屏幕的一部分。在显示模态视图时，底层视图的可见部分会变暗。表 13-2 列出了可用的样式。

| 样式 | 说明 |
| :--- | :--- |
| PageSheet | 竖屏的全高和全宽（因此在竖屏模式下显示为全屏，但在横屏模式下背景视图在两侧可见） |
| FormSheet | 小型居中视图 |
| FullScreen | 全屏（与早期 iPhone OS 版本相同） |
| CurrentContext | 继承父视图控制器使用的相同样式 |

显示模态视图时，您还可以从四种不同的动画样式中进行选择，如表 13-3 所示。

| 样式 | 说明 |
| :--- | :--- |
| CoverVertical | 从屏幕底部滑上来，完成后再滑回去。 |
| FlipHorizontal | 水平从右向左翻转，以显示前一个视图“背面”上的模态视图。完成后动画会反向播放。 |
| CrossDissolve | 旧视图淡出的同时，模态视图淡入。 |
| PartialCurl | 当前视图的一个角卷起，以露出下方的模态视图。仅当父视图控制器为全屏时才能使用此过渡效果，并且使用此样式时无法呈现任何其他模态视图。 |

清单 13-8 包含两个新方法，供您的 `AppDelegate` 使用，以通过 `UIViewController` 上的 `PresentModalViewController()` 和 `DismissModalViewController()` 方法使用不同的过渡样式来显示和隐藏模态视图。

```
LISTING 13-8: Showing a modal view (iPad05\Main.cs)

public void ShowModal(int buttonId)
{
    switch (buttonId)
```

## 清单 13-8（续）

```
{
case 1:
modalView = new MyModalViewController(this, "PageSheet", 0);
modalView.ModalTransitionStyle = UIModalTransitionStyle.CrossDissolve;
modalView.ModalPresentationStyle = UIModalPresentationStyle.PageSheet;
break;
case 2:
modalView = new MyModalViewController(this, "FormSheet", 0);
modalView.ModalTransitionStyle = UIModalTransitionStyle.CoverVertical;
modalView.ModalPresentationStyle = UIModalPresentationStyle.FormSheet;
break;
case 3:
modalView = new MyModalViewController(this, "FullScreen", 500);
modalView.ModalTransitionStyle = UIModalTransitionStyle.PartialCurl;
modalView.ModalPresentationStyle = UIModalPresentationStyle.FullScreen;
break;
}
this.SplitViewController.PresentModalViewController(modalView, true);
}
public void HideModal()
{
this.SplitViewController.DismissModalViewControllerAnimated(true);
}
```

然后在每个按钮的 TouchUpInside 委托中（在清单 13-6 中）添加以下行，以测试每种模态样式：

```
_appd.ShowModal(1); // or 2 or 3
```

图 13-10 显示了生成的 PageSheet、FormSheet 和 FullScreen 模态呈现样式。

![](img/8f0825854326e68f873b72966000c7ec_321_0.png)

## 图 13-10

## 识别手势

触摸手势是 iPhone 和 iPad 用户界面的重要组成部分；然而，早期版本的 iPhone OS 需要进行一些编程才能响应手势。iPhone OS 3.2 引入了表 13-4 中显示的六种手势，以简化响应这类用户交互所需的代码。

| 类 | 手势 |
|---|---|
| UITapGestureRecognizer | 轻点可配置次数 |
| UIPinchGestureRecognizer | 将手指捏在一起或分开（用于缩放） |
| UIPanGestureRecognizer | 通过在屏幕上拖动手指进行平移 |
| UISwipeGestureRecognizer | 向任何方向滑动 |
| UIRotationGestureRecognizer | 使用向相反方向移动的手指进行旋转 |
| UILongPressGestureRecognizer | 按住手指 |

清单 13-9 展示了如何使用 UITapGestureRecognizer 来检测并响应双击。重要代码行如下：

- 创建 UITapGestureRecognizer 的实例以监视此类手势。
- 将 NumberOfTapsRequired 属性设置为 2 以检测双击。您也可以选择响应“三击”或“四击”。
- 调用 AddTarget() 方法，告知识别器在检测到手势时应调用哪个方法。通常您会将其指定为类，并创建一个新的 Selector 以指示要调用的方法。
- 使用 AddGestureRecognizer() 方法将手势识别器“注册”到您希望可双击的 UIView 上。请注意，UIImageView 还需要将 UserInteractionEnabled 设置为 true。
- 声明处理双击的方法，并使用传递给 AddTarget() 的相同 Selector 字符串通过导出属性对其进行标记。只要导出字符串和 Selector 字符串匹配，C# 方法名称就不重要。
- 在该方法中，您可以从 UIGestureRecognizer sender 捕获有关双击事件的详细信息，例如点击发生的位置。您必须传入希望坐标相对于的 UIView——在大多数情况下，这将是检测到事件的视图（在示例代码中是一个 UIImageView）。然后，您的代码可以使用这些坐标来响应双击。

```
LISTING 13-9: DoubleTap Gesture (iPad06\MyViewController.cs)
[Register("MyViewController")]
public class MyViewController : UIViewController
{
    AppDelegate appd;
    UIImage image;
    public MyViewController (AppDelegate app)
```

## 清单 13-9（续）

```
{
appd = app;
image = UIImage.FromFile("GoldenGate.jpg");
appd.Image.Image = image;
appd.Image.UserInteractionEnabled = true;

UITapGestureRecognizer doubletap = new UITapGestureRecognizer();
doubletap.NumberOfTapsRequired = 2;
doubletap.AddTarget(this,
new MonoTouch.ObjCRuntime.Selector("DoubleTapSelector"));
appd.Image.AddGestureRecognizer(doubletap);
}
[Export("DoubleTapSelector")]
public void DoubleTap (UIGestureRecognizer sender)
{
var locInView = sender.LocationInView(sender.View);
appd.Text.Text += "\n[DoubleTap] " + sender.State +
" Location: " + locInView.X + "," + locInView.Y;
}
public override bool ShouldAutorotateToInterfaceOrientation
(UIInterfaceOrientation toInterfaceOrientation)
{
return true;
}
}
```

当您在图像中的任何位置双击时，DoubleTap() 方法会被调用一次，且坐标将被添加到滚动文本区域。这称为离散手势。UILongPressGestureRecognizer 也表示一种离散手势，它只向 Selector 生成一条消息。

类似的代码可用于响应其他手势，例如捏合和平移。清单 13-10 和 13-11 分别展示了如何响应捏合和平移。UITapGestureRecognizer 与 UIPinchGestureRecognizer 和 UIPanGestureRecognizer 之间存在一个非常重要的区别：后者这些手势是随时间进行的，在手势进行过程中会向 Selector 发送多个操作消息。这些称为连续手势，它们需要更复杂的 Selector 代码来检查 state 属性，以帮助决定如何处理每条消息，并检测手势何时完成（无论是成功还是失败）。

## 清单 13-10：捏合手势 (iPad06/MyViewController.cs)

```
public Initialize ()
{
// ... image setup code ...
UIPinchGestureRecognizer pinch = new UIPinchGestureRecognizer();
pinch.AddTarget(this, new MonoTouch.ObjCRuntime.Selector("PinchSelector"));
appd.Image.AddGestureRecognizer(pinch);
}
[Export("PinchSelector")]
public void Pinch (UIGestureRecognizer sender)
```
