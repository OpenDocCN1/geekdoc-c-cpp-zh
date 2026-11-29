

借助手势识别器类，当 iOS 判定用户进行了轻点、捏合、旋转、轻扫、拖拽或长按时，你可以触发回调。这些检测能力简化了基于触摸的界面的开发。你可以自己编写代码以提高可靠性，但大多数开发者会发现，系统自带的手势识别器对于许多应用需求来说已经足够健壮。本章中你会找到若干基于识别器的示例方案。由于所有识别器的工作方式基本相同，你可以轻松地将这些方案扩展到你特定的手势识别需求上。

以下是新版 iOS SDK 中内置的手势类型概览：

-   轻点（Taps）——轻点对应屏幕上的单指或多指轻点。用户可以用一个或多个手指轻点；你可以通过手势识别器属性指定需要多少根手指，以及要检测多少次轻点。你可以创建一个适用于单指轻点的轻点识别器，也可以创建更精细的识别器，例如查找双指三击的识别器。
-   轻扫（Swipes）——轻扫是沿单一基本方向（上、下、左或右）移动的短距离单指或多点触控手势。它们不能偏离该主方向太远。你设置希望识别器处理的方向。识别器会将检测到的方向作为属性返回。
-   捏合（Pinches）——要捏合或张开，用户必须在一次动作中将两根手指靠紧或分开。识别器返回一个比例因子，表示捏合的程度。
-   旋转（Rotations）——要旋转，用户同时移动两根手指，顺时针或逆时针方向，产生角度旋转作为主要返回属性。
-   拖拽（Pans）——当用户将手指在屏幕上拖动时发生拖拽。识别器确定该拖动所产生的平移变化。
-   长按（Long presses）——要创建长按，用户触摸屏幕并将手指（或几根手指）按住指定的时间。你可以指定在识别器触发前必须使用多少根手指。

## 示例方案：添加简单的直接操作界面

在继续学习更现代（也更常用）的手势识别器之前，请花时间理解并探索响应用户触摸的传统方法。通过学习简单的 UIResponder 触摸事件处理机制，你会对触摸界面有更深入的理解。

当你使用直接操作时，设计重心从 UIViewController 转移到 UIView。视图，或者更确切地说是 UIResponder，构成了直接操作开发的核心。你通过自定义派生自 UIResponder 类的方法来创建基于触摸的界面。

示例方案 1-1 以触摸的实际运作为核心。本例创建了一个 UIImageView 的子类，名为 DragView，并为该类添加了触摸响应能力。由于这是一个图像视图，启用用户交互非常重要（即 setUserInteractionEnabled:YES）。该属性会影响视图的所有子视图以及视图本身。大多数视图通常都启用了用户交互，但 UIImageView 是一个让大多数初学者犯难的例外；苹果显然认为人们一般不会在 UIImageView 上使用触摸。

该方案的工作原理是更新视图的 center，使其与屏幕上触摸的移动相匹配。当用户首次触摸任意 DragView 时，对象会将起始位置存储为相对于视图原点的偏移量。当用户拖动时，视图会跟随手指移动——始终保持相同的原点偏移，从而使移动感觉自然。移动通过更新对象的 center 来实现。示例方案 1-1 计算 x 和 y 偏移量，并在每次触摸移动后根据这些偏移量调整视图中心。

被触摸时，视图会跳到最前面。这是由于 touchesBegan:withEvent: 方法中的一次调用。代码告诉拥有该 DragView 的父视图将此视图置于最前。这使得活动元素始终显示在界面的最前面。

本方案没有实现 touchesEnded:withEvent: 或 touchesCancelled:withEvent: 方法。它只关注屏幕上对象的移动。当用户停止与屏幕交互时，该类便没有更多工作要做。

### 示例方案 1-1 创建可拖动的视图

```
@implementation DragView
{
    CGPoint startLocation;
}

- (instancetype)initWithImage:(UIImage *)anImage
{
    self = [super initWithImage:anImage];
    if (self)
    {
        self.userInteractionEnabled = YES;
    }
    return self;
}

- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Calculate and store offset, pop view into front if needed
    startLocation = [[touches anyObject] locationInView:self];
    [self.superview bringSubviewToFront:self];
}

- (void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Calculate offset
    CGPoint pt = [[touches anyObject] locationInView:self];
    float dx = pt.x - startLocation.x;
    float dy = pt.y - startLocation.y;
    CGPoint newCenter = CGPointMake(
        self.center.x + dx,
        self.center.y + dy);
    // Set new location
    self.center = newCenter;
}
@end
```

### 获取本方案代码

要找到本方案的完整示例项目，请在浏览器中访问
https://github.com/erica/iOS-7-Cookbook，然后进入第 1 章对应的文件夹。

## 示例方案：添加拖拽手势识别器

借助手势识别器，你可以实现与示例方案 1-1 中相同的交互效果，而无需如此直接地处理触摸事件。拖拽手势识别器用于检测拖动手势。它允许你指定一个回调，每当 iOS 感知到拖拽时就会触发。

示例方案 1-2 通过在视图首次初始化时向视图添加一个识别器，来模拟示例方案 1-1 的行为。当 iOS 检测到用户在 DragView 实例上拖动时，handlePan: 回调会更新视图的 center，使其与拖动的距离相匹配。

这段代码使用了一种看似奇怪的距离计算方式。它将视图的初始位置存储在一个实例变量（previousLocation）中，然后每次视图通过拖拽检测回调更新时，都从该点计算偏移量。这让你可以使用仿射变换或应用 setTranslation:inView: 方法；通常你不会像这里这样移动视图的 center。本方案创建一对 dx/dy 偏移量，并将该偏移应用到视图的 center，从而改变视图实际的 frame。

与简单的偏移不同，仿射变换允许你一次性有意义地处理旋转、缩放和平移。为了支持变换，手势识别器以绝对方式而非相对方式提供其坐标变化。UIPanGestureRecognizer 不会发出迭代的偏移向量，而是返回单个向量，表示相对于某个视图坐标系的平移，通常是所操作视图的父视图的坐标系。这种向量平移非常适合简单的仿射变换计算，并且可以在数学上与其他变化组合，产生一个统一的变换，表示同时应用的所有变化。

以下是 handlePan: 方法的样子，它使用直接的变换且不存储任何状态：

```
- (void)handlePan:(UIPanGestureRecognizer *)uigr
{
    if (uigr.state == UIGestureRecognizerStateEnded)
    {
        CGPoint newCenter = CGPointMake(
            self.center.x + self.transform.tx,
            self.center.y + self.transform.ty);
        self.center = newCenter;
    }

    CGAffineTransform theTransform = self.transform;
    theTransform.tx = 0.0f;
    theTransform.ty = 0.0f;
    self.transform = theTransform;

    return;
}

CGPoint translation = [uigr translationInView:self.superview];
CGAffineTransform theTransform = self.transform;
theTransform.tx = translation.x;
theTransform.ty = translation.y;
self.transform = theTransform;
}
```

注意识别器如何检查交互是否结束，然后更新视图位置并重置变换的平移量。这种改法不需要任何本地存储，并且可以省去 touchesBegan:withEvent: 方法。如果不做这些修改，示例方案 1-2 就必须存储之前的状态。

### 示例方案 1-2 使用拖拽手势识别器拖动视图

```
@implementation DragView
{
    CGPoint previousLocation;
}

- (instancetype)initWithImage:(UIImage *)anImage
{
    self = [super initWithImage:anImage];
    if (self)
    {
        self.userInteractionEnabled = YES;
        UIPanGestureRecognizer *panRecognizer =
            [[UIPanGestureRecognizer alloc]
            initWithTarget:self action:@selector(handlePan:)];
    }
```

