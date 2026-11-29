
### 获取此食谱的代码

要查找此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并前往第 5 章的文件夹。

## 食谱：响应方向变化

设备的屏幕几何形状可能会影响你希望如何布局界面。例如，横向宽高比可能无法提供足够的垂直空间来容纳所有内容。请参见图 5-10。纵向布局将 iTunes 专辑封面放置在专辑名称、艺术家姓名和带有专辑价格的“购买”按钮上方。横向布局将专辑封面移至左侧，并将专辑名称、艺术家和“购买”按钮放置在右下角。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_239_0.png)

图 5-10 纵向和横向布局中的相同内容。

为了实现这一点，你的布局约束必须是方向感知的。食谱 5-5 中的 `updateViewControllerConstraints` 方法会根据当前方向刷新你的约束。这包括移除所有现有约束并设置新的约束。在 `willAnimateRotationToInterfaceOrientation:duration:` 中调用此方法。这会创建一个平滑的视觉更新，与界面其余部分的动画相匹配。此外，此旋转方法发生在视图控制器的 `interfaceOrientation` 属性被设置为新方向之后（与 `willRotateToInterfaceOrientation:duration:` 不同）。当在更新方法中评估界面方向以生成适当的约束时，它将被正确设置。

食谱 5-5 使用了许多约束宏，这些宏在章节末尾有详细说明。

## 食谱 5-5 更新视图约束

```
-(void)updateViewControllerConstraints
{
    [self.view removeConstraints:self.view.constraints];

    NSDictionary *bindings = NSDictionaryOfVariableBindings(
        imageView, titleLabel, artistLabel, button);

    if (IS_IPAD ||
        UIDeviceOrientationIsPortrait(self.interfaceOrientation) ||
        (self.interfaceOrientation == UIDeviceOrientationUnknown))
    {
        for (UIView *view in @[imageView,
                               titleLabel, artistLabel, button])
        {
            CENTER_VIEW_H(self.view, view);
            CONSTRAIN_VIEWS(self.view, @"|V:-80-[imageView]-30-\
                [titleLabel]-0)-[artistLabel]-15-[button]->=0)-|",
                bindings);
        }
    }
    else
    {
        // Center image view on left
        CENTER_VIEW_V(self.view, imageView);

        // Lay out remaining views
        CONSTRAIN(self.view, imageView, @"H:|-[imageView]*");
        CONSTRAIN(self.view, titleLabel, @"H:[titleLabel]-15-*");
        CONSTRAIN(self.view, artistLabel, @"H:[artistLabel]-15-*");
        CONSTRAIN(self.view, button, @"H:[button]-15-*");
        CONSTRAIN_VIEWS(self.view, @"V:|-(>0)-[titleLabel]->=0)\
            -[artistLabel]-15-[button]");

        // Make sure titleLabel doesn't overlap
        CONSTRAIN_VIEWS(self.view,
            @"H:[imageView]->=0)-[titleLabel]*", bindings);
    }
}
// Catch rotation changes
- (void)willAnimateRotationToInterfaceOrientation:
(UIInterfaceOrientation)toInterfaceOrientation
duration:(NSTimeInterval)duration
{
    [super willAnimateRotationToInterfaceOrientation:
    toInterfaceOrientation duration:duration];
    [self updateViewControllerConstraints];
}
```

### 获取此食谱的代码

要查找此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并前往第 5 章的文件夹。

## 调试你的约束

在通过代码添加约束时，你遇到的最常见问题是模糊和不可满足的布局。预计你会在 Xcode 调试控制台上花费大量时间，并且当你看到以“无法同时满足约束”短语开头的大量信息转储时，不要感到惊讶。

iOS 在运行时尽力告知你哪些约束无法被满足，以及为了继续执行必须打破哪些约束。通常，它会建议一个约束列表，让你评估以查看哪一项导致了问题。这通常看起来像这样：

以下列表中可能至少有一个约束是你不想要的。请尝试这样做：(1) 查看每个约束，尝试找出你未预期的那个；(2) 找到添加不需要的约束的代码并修复它。（注意：如果你看到了无法理解的 NSAutoresizingMaskLayoutConstraints，请参阅 UIView 属性 translatesAutoresizingMaskIntoConstraints 的文档）

```
(
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e9b0 h=-- v=-- &
UILabelContainerView:0x6e4f040.height == UIView:0x95e2a90.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e5a0 h=-- v=-- &
UILabelContainerView:0x6e4f040.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e5650 height>
UILabelContainerView:0x6e4f040.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e92f0 h=-- v=-- &
UILabelContainerView:0x6e4f040.height>",
"UIViewControllerWrapperView:0x6e9b0d0.height ==",
"UINavigationTransitionView:0x6e5b5660.height = 64>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e579b0 h=-- v=-- &
UILabelContainerView:0x6e4f040.height>",
"UIViewControllerWrapperView:0x6e9b0d0.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5ed40 h=-- v=-- &
V: [UIWindow:0x6e528a0(480)]>",
)
```

```
"*<NSAutoresizingMaskLayoutConstraint:0x6bb6e90 h=-- v=-- &
UILabel:0x6bb3730.midY ==",
"*<NSLayoutConstraint:0x6bb6e8c0 UILabel:0x6bb3730.centerY ==
UIView:0x6baef20.centerY>"
```

如果你收到此类消息，很可能是你忘记了关闭其中一个视图的 `translatesAutoresizingMaskIntoConstraints`。如果你看到一个列出的 `NSAutoresizingMaskLayoutConstraint`，并且它与例如你正在布局的 `UILabel` 相关联（如本例所示），这是关于问题所在的大提示。导致问题的两个约束在上面的片段中高亮显示。

在其他情况下，你可能会有相互冲突的必需约束，因为其中一个与另一个的说法相矛盾。在上述转储中，约束要求视图既居中对齐又左对齐。为了继续执行，布局系统必须做出选择。它决定取消 Y 轴居中的要求，允许视图与其父视图的顶部对齐：

```
Will attempt to recover by breaking constraint:
<NSLayoutConstraint:0x6e94250 UILabel:0x6bb90e0.centerY ==
UIView:0x6b85a50.centerY>
```

虽然约束转储可能令人望而生畏，但某些策略可以提供帮助。首先，在编写代码时，一点一点地开发你的布局。这有助于你确定何时开始出现故障。其次，考虑使用即将在列表 5-1 中介绍的宏。没有理由让你的代码充斥着重复的“与超视图对齐”和“设置大小到 b y m”。最后，如果不需要在代码中设置你的约束，可以考虑使用提供的 IB 工具来简化你的视觉布局工作。

## 食谱：描述约束

在开发和调试约束时，你可能会发现生成任意 `NSLayoutConstraint` 的人类可读描述很有用。食谱 5-6 构建简洁的字符串，以方程的形式描述约束，如下所示：

- (1000) [UILabel:6b32a0].right <= [self].right
- (750) [self].width == ([self].height * 1.778)
- (750) [UILabel:6bb32a0].leading == ([UILabel:6ed7e70].trailing + 60.000)

此食谱将约束实例转换为这些文本表示形式。它这样做是在正在考虑其约束的视图的上下文中进行的（因此除了按类和内存地址列出的特定子视图外，还包括对 self 和 supervision 的引用）。

请注意，并非每个约束都包含两个项。约束可能仅引用自身（如第二个示例，它将其宽度设置为其高度的乘数）。在这些情况下，`item2` 属性始终为 nil。

