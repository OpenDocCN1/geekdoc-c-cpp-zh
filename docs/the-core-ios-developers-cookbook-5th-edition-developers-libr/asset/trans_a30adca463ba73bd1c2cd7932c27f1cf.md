

## 操作指南：处理视图 frame

convertRect:toView: 和 convertRect:fromView: 处理的是 CGRect 结构，而不是 CGPoint 结构。

请注意，iOS 设备的坐标系可能与其用于显示的像素系统并不一致。以 iPhone 4S 上离散的 640×960 像素 Retina 显示屏为例，在 SDK 中它是通过一个连续的 320×480 坐标系（以点为单位定义）来寻址的。尽管你可以提供更高画质的素材来填满 Retina 显示设备上的那些像素，但你在代码中以点指定的任何位置，其访问的坐标都是基于较低像素密度单位的分辨率的。以点为单位的位置 (160.0, 240.0) 无论像素密度如何，都大致位于 3.5 英寸 iPhone 或 iPod touch 屏幕的中心。而在使用 Retina 显示屏的 4 英寸 iPhone 和 iPod touch 上，该中心点变为 (160.0, 284.0)。

> 注意
> UIScreen 类提供了一个名为 scale 的属性，它定义了显示屏的像素密度与其点系统之间的关系。屏幕的 scale 用于从视图系统的逻辑坐标空间（以点为单位度量，约等于 1/160 英寸）转换为物理像素坐标。Retina 显示屏使用 2.0 的 scale，非 Retina 显示屏使用 1.0 的 scale。

当你手动更改视图的 frame（而不是让 Auto Layout 去做这些脏活）时，你更新的是它的大小（即宽度和高度）以及位置。例如，你可以按如下方式移动一个 frame：

```
CGRect initialRect = CGRectMake(0.0f, 0.0f, 100.0f, 100.0f);
myView = [[UIView alloc] initWithFrame:initialRect];
[topView addSubview:myView];
myView.frame = CGRectMake(0.0f, 30.0f, 100.0f, 100.0f);
```

这段代码创建了一个位于 (0.0, 0.0) 的子视图，然后将其向下移动到 (0.0, 30.0)。

这种移动视图的做法相当少见。iOS SDK 并不期望你通过更改 frame 来移动视图。相反，它关注的是视图的位置。推荐的做法是设置视图的 center。这是一个视图属性，你可以直接设置：

```
myView.center = CGPointMake(160.0f, 55.0f);
```

尽管你可能期望 SDK 提供一种通过更新 origin 来移动视图的方式，但并不存在这样的选项。自己构建一个视图类的 category 相当容易。取出视图的 frame，将 origin 设为所需的点，然后用这一改动更新 frame。下面这段代码创建了一个新的 origin 属性，让你可以获取和更改视图的 origin：

```
- (void)setOrigin:(CGPoint)aPoint
{
    CGRect newFrame = self.frame;
    newFrame.origin = aPoint;
    self.frame = newFrame;
}
```

由于这个扩展使用了如此显而易见的属性名，如果 Apple 最终实现了这里展示的功能，你的代码可能会因名称冲突而崩溃。在本书的示例中，我们大量使用显而易见的名称。这样可以让代码片段更易读，并减少识别所演示内容时的认知负担。请避免在生产代码中使用显而易见的名称。使用你个人或公司的首字母作为前缀，有助于区分内部代码。

当你移动一个视图时，不需要担心诸如矩形区域被暴露或隐藏之类的问题。iOS 会负责重绘。这让你可以把视图当作实实在在的物件来对待，并将渲染问题交给 Cocoa Touch 处理。

## 调整大小

在最简单的使用模式中，视图的 frame 和 bounds 控制其大小。正如你已经看到的，frame 定义了视图在其父视图坐标系中的位置。如果 frame 的 origin 设为 (0.0, 30.0)，该视图在父视图中会紧贴左侧显示，并距顶部偏移 30 点。在非 Retina 显示屏上，这相当于向下 30 像素；在 Retina 显示屏上，则是向下 60 像素。

bounds 在视图自身的坐标系中定义该视图。因此，视图 bounds 的 origin（即 myView.bounds）通常为 (0.0, 0.0)。对于大多数视图，其 size 与正常范围一致——即 frame 的 size 属性。（对于某些类（如 UIScrollView）并不总是如此，其范围可能超出可视显示区域。）

你可以通过调整 frame 或 bounds 来更改视图的大小。实际上，你更新的是这些结构中的 size 部分。与移动 origin 一样，创建你自己的视图工具方法来直接完成这件事很简单：

```
- (void)setSize:(CGSize)aSize
{
    CGRect newBounds = self.bounds;
    newBounds.size = aSize;
    self.bounds = newBounds;
}
```

当已显示的视图大小发生变化时，视图本身会实时更新。根据视图内元素的定义方式以及视图自身的类，子视图可能会缩小或移动以适应，也可能被裁剪，这取决于若干标志以及视图是否参与了 Auto Layout 系统：

-   autoresizesSubviews 属性决定视图在更新其 bounds 时是否自动调整子视图的大小。
-   视图的 autoresizingMask 属性定义视图如何响应其父视图 bounds 的变化。如果某个视图参与了约束系统，该 mask 会被忽略，视图将由 iOS 的 Auto Layout 系统进行调整。
-   clipsToBounds 标志决定子视图在视图 bounds 之外是否可见。被裁剪时，只显示父视图 bounds 内的内容。你可以在视图上使用 sizeToFit，使其调整大小以包含所有子视图。
-   contentMode 属性与其他视图调整大小的属性相关，但它指定的是当 bounds 更新时视图的图层（其内容位图）如何调整。该属性可以设置为多种缩放、居中和适配选项，在处理图像视图时最能体现其作用。

## 注意

bounds 会受到视图 transform 的影响，transform 是一个改变视图外观的数学组件。在处理 transform 时不要操作视图的 frame，因为这样做可能不会产生预期的结果。（本章后面介绍了一些变通方法。）例如，经过 transform 之后，frame 的 origin 在数学上可能不再与 bounds 的 origin 对应。更新视图的常规顺序是：先设置 frame 或 bounds，然后设置 center，最后（如适用）设置 transform。

有时，你需要先把视图调整大小，再将其添加到新的父视图中。例如，你可能有一个要放入警告视图（alert view）的图像视图。为了在不改变宽高比的情况下让该视图适配到位，你可以使用类似下面的方法来确保高度和宽度都相应地缩放：

```
- (void)fitInSize:(CGSize)aSize
{
    CGFloat scale;
    CGRect newframe = self.frame;

    if (newframe.size.height > aSize.height)
    {
        scale = aSize.height / newframe.size.height;
        newframe.size.width *= scale;
        newframe.size.height *= scale;
    }

    if (newframe.size.width > aSize.width)
    {
        scale = aSize.width / newframe.size.width;
        newframe.size.width *= scale;
        newframe.size.height *= scale;
    }

    self.frame = newframe;
}
```

## CGRect 与 center

正如你所见，UIView 实例使用一个由 origin 和 size 组成的 CGRect 结构来定义其 frame。CGRect 结构中不包含对中心点的任何引用。同时，当你移动一个视图时，UIView 实例依赖其 center 属性来更新视图的位置。遗憾的是，Core Graphics 并不把 center 作为矩形的主要概念。就 center 而言，Core Graphics 内置的工具仅限于获取矩形沿 x 轴或 y 轴的中点。

你可以通过构建在基于 origin 的 CGRect 结构与基于 center 的 UIView 对象之间进行协调的函数来弥合这一差距。这样的函数通过由 x 和 y 中点构建一个点，从矩形中取出 center。它接受一个参数——一个矩形，并返回其中心点：

```
CGPoint CGRectGetCenter(CGRect rect)
{
    CGPoint pt;

    pt.x = CGRectGetMidX(rect);
    pt.y = CGRectGetMidY(rect);

    return pt;
}
```

按中心点移动矩形是另一个可能很有用的函数，它模仿了 UIView 的工作方式。例如，假设你需要把视图移动到新位置，但必须让它保持在父视图的 frame 之内。为了在移动之前进行测试，你可以使用类似下面的函数把视图 frame 偏移到一个新的 center：

```
CGRect CGRectMoveToCenter(CGRect rect, CGPoint center)
{
    CGRect newrect = CGRectZero;

    newrect.origin.x = center.x-(rect.size.width/2.0);
    newrect.origin.y = center.y-(rect.size.height/2.0);
    newrect.size = rect.size;

    return newrect;
}
```

然后你可以用父视图来测试这个偏移后的 frame（使用 CGRectContainsRect()），确保视图不会跑到其容器之外。

你经常需要把一个视图居中到另一个视图之中。在添加子视图时传入外层视图的 bounds（子视图坐标系需要从 0, 0 开始），或者在把视图添加到外层视图的父视图时传入其 frame，就可以取得一个对应于居中子矩形的矩形：

```
CGRect CGRectCenteredInRect(CGRect subRect, CGRect mainRect)
{
    CGPoint xOffset = CGRectGetMidX(mainRect)-CGRectGetMidX(subRect);
    CGPoint yOffset = CGRectGetMidY(mainRect)-CGRectGetMidY(subRect);

    return CGRectOffset(subRect, xOffset, yOffset);
}
```

