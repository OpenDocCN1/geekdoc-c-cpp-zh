

某些视图支持特定的操作，而其他视图则不支持。在使用菜单时，这种支持往往与状态相关联。例如，如果视图没有可供复制的内容，你就不希望提供复制命令。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_73_0.png)

图 1-6 上下文弹出菜单让你可以为第一响应者视图添加交互式操作。

## 方案 1-14 为交互式视图添加菜单

```objectivec
- (BOOL)canBecomeFirstResponder
{
    // Menus only work with first responders
    return YES;
}

- (void)pressed:(UILongPressGestureRecognizer *)recognizer
{
    if ([self becomeFirstResponder])
    {
        NSLog(@"Could not become first responder");
        return;
    }

    UIMenuController *menu = [UIMenuController sharedMenuController];
    UIMenuItem *pop = [[UIMenuItem alloc]
    initWithTitle:@"Pop" action:@selector(popSelf)];
    UIMenuItem *rotate = [[UIMenuItem alloc]
    initWithTitle:@"Rotate" action:@selector(rotateSelf)];
    UIMenuItem *ghost = [[UIMenuItem alloc]
    initWithTitle:@"Ghost" action:@selector(ghostSelf)];
    [menu setMenuItems:@[pop, rotate, ghost]];

    [menu setTargetRect:self.bounds inView:self];
    menu.arrowDirection = UIMenuControllerArrowDown;
    [menu update];
    [menu setMenuVisible:YES];
}
```

```objectivec
- (instancetype)initWithImage:(UIImage *)anImage
{
self = [super initWithImage:anImage];
if (self)
{
self.userInteractionEnabled = YES;
UILongPressGestureRecognizer *pressRecognizer =
[[UILongPressGestureRecognizer alloc] initWithTarget:self
action:@selector(pressed:)];
[self addGestureRecognizer:pressRecognizer];
}
return self;
}
```

## 获取本方案的代码

要找到本方案的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第 1 章对应的文件夹。

## 小结

UIView 及其底层的图层提供了用户在屏幕上看到的组件。触摸输入让用户可以通过 UITouch 类和手势识别器直接与视图交互。正如本章所示，即使在其最基本的形态下，基于触摸的界面也能提供易于实现的灵活性和强大能力。你了解了如何在屏幕上移动视图以及如何限制这种移动。你读到了如何测试触摸，以判断视图是否应该对其做出响应。你看到了如何在一个视图上“绘制”，以及如何将识别器附加到视图上以解释手势并做出响应。以下是一组关于本章各方案的想法，在继续往下读之前，你或许值得思考一下：

- 要具体。iOS 设备的触摸屏性能良好。为什么不让用户拖动屏幕上的项目，或者用手指描画线条呢？这增添了真实感，也体现了平台的交互性。

- 用户每只手通常有五指。尤其是 iPad，提供了大量的屏幕空间。在合理的情况下，当可以把交互扩展到多点触控领域时，不要把自己局限在单指界面上，前提是屏幕空间允许。

- 扎实的 Quartz 图形和 Core Animation 基础会成为你的朋友。使用 drawRect:，你可以构建任何你想要的定制 UIView 呈现效果，包括文本、贝塞尔曲线、涂鸦等等。

- 如果 Cocoa Touch 没有提供你想要的那种专用手势识别器，那就自己写一个。这并不难，不过在考虑你的自定义识别器可能经历的状态时，尽可能周全会很有帮助。

- 尽可能使用多点触控，尤其是当你可以扩展应用程序、让不止一位用户同时触摸屏幕时。当稍微多写一点代码就能为多人使用打开机会之门时，不要把自己局限在单人单触的交互上。

- 去探索吧！本章只是浅显地触及了你在应用程序中使用直接操作的各种方式。把这份材料当作一个起点，去探索 UITouch 类的完整“词汇表”。

## 构建和使用控件

`UIControl` 类是许多 iOS 交互元素的基础，例如按钮、文本框、滑块和开关。这些视图对象的共同点不仅仅在于它们都派生自同一个祖先类。所有控件都使用相似的布局范式和目标-操作触发器。学会创建一个控件，无论它多么专门化，都能教会你所有控件的工作方式。控件在视觉上可能显得独特而专门化，但它们使用的是同一种设计模式。本章介绍控件及其用法。你将发现如何以多种方式构建和定制控件。本章介绍了一系列控件方案——从平淡无奇的到鲜为人知的——你可以在自己的应用中重复使用它们。

### `UIControl` 类

在 iOS 中，控件指的是一个为交互而设计的预构建对象库中的成员。控件包括按钮和文本框、滑块和开关，以及 Apple 提供的其他对象。控件的作用是把用户交互转换为回调。用户触摸并操作控件，并在此过程中与你的应用程序通信。

`UIControl` 类位于控件类树的根部。控件是 `UIView` 的子类，它们从 `UIView` 继承所有用于显示和布局的属性。子类增加了一种响应机制，使视图具备交互性。

所有控件都实现了在用户与其界面交互时分发消息的方式。控件使用目标-操作模式发送消息。当你定义一个新控件时，你要告诉它谁接收消息（`target`）、发送什么消息（`action`），以及何时发送这些消息（触发条件，例如用户在控件边界内完成一次触摸）。

### 目标-操作

目标-操作设计模式提供了一种响应低层用户交互的方式。你几乎只会在 `UIControl` 类的子类中遇到这种模式。使用目标-操作，你告诉控件在某个特定的用户事件发生时向给定对象发送消息。例如，你会指定当用户按下按钮或调整滑块时哪个对象接收某个选择器。

你提供一个任意的选择器。该选择器在运行时不会被检查，因此在准备代码时要谨慎。如果你指定的选择器未被声明，编译器会发出警告，希望借此防止选择器中的拼写错误被忽略，从而导致运行时崩溃。下面的代码片段设置了一组目标-操作对，当用户在按钮内部松开触摸时调用 playSound: 选择器。如果目标（self）没有实现该方法，应用程序会在运行时因调用未定义的方法而崩溃：

```
[button addTarget:self action:@selector(playSound:)
forControlEvents:UIControlEventTouchDownInside];
```

目标-操作不像委托那样依赖一套既定的方法词汇表。与委托及其必需协议不同，这里无法保证存在 playSound: 的实现。确保回调指向一个已存在的方法是开发者自己的责任。谨慎的程序员会在为给定选择器指定目标-操作对之前先测试目标。下面是一个例子：

```
if ([someObject respondsToSelector:@selector(playSound:)]) {
[button addTarget:someObject action:@selector(playSound:)
forControlEvents:UIControlEventTouchDownInside];
}
```

标准的 UIControl 目标-操作对总是传递零个、一个或两个参数。这些可选参数提供交互对象（例如被操作的按钮、滑块或开关）以及一个表示用户输入的 UIEvent 对象。你的选择器可以选择传递交互对象，或者同时传递交互对象和事件。在前面的例子中，选择器使用了一个参数：被点击的 UIButton 实例。这种自引用——即被触发的对象随调用一起传入——使你能够构建更通用的操作代码，从而知道是哪个控件产生了回调。

## 控件的种类

系统提供的 UIControl 家族成员包括按钮、分段控件、开关、滑块、页面控件和文本框。这些控件都可以在 Interface Builder（IB）的对象库中找到（Command-Control-Option-3，View > Utilities > Show Object Library），如图 2-1 所示。

