

只要找到一个满足此条件的边缘，`intersectsView:` 方法就会返回 **NO**。如果存在一条线能够分离一个对象中的所有点与另一个对象中的所有点，那么这两个视图在几何上就不可能相交。

如果全部八项测试都失败（第一个视图的四条边缘，第二个视图的四条边缘），该方法会断定这两个视图确实相交。它会返回 **YES**。

## 配方 4-5 获取变换值

```
@implementation UIView (Transform)
```

```
-(CGFloat)xScale
{
    CGAffineTransform t = self.transform;
    return sqrt(t.a * t.a + t.c * t.c);
}
```

```
-(CGFloat)yScale
{
    CGAffineTransform t = self.transform;
    return sqrt(t.b * b + t.d * t.d);
}
```

```
-(CGFloat)rotation
{
    CGAffineTransform t = self.transform;
    return atan2f(t.b, t.a);
}
```

```
-(CGFloat)tx
{
    CGAffineTransform t = self.transform;
    return t.tx;
}
```

```
-(CGFloat)ty
{
    CGAffineTransform t = self.transform;
    return t.ty;
}
```

```
// The following three methods move points into and out of the
// transform coordinate system whose origin is at the view center

-(CGPoint)offsetPointToParentCoordinates:(CGPoint *)aPoint
{
    return CGPointMake(aPoint.x + self.center.x,
                       aPoint.y + self.center.y);
}
```

```
- (CGPoint)pointInViewCenterTerms:(CGPoint)aPoint
{
    return CGPointMake(aPoint.x - self.center.x, aPoint.y - self.center.y);
}
```

```
- (CGPoint)pointInTransformedView:(CGPoint)aPoint
{
    CGPoint offsetItem = [self pointInViewCenterTerms:aPoint];
    CGPoint updatedItem = CGPointApplyAffineTransform(
        offsetItem, self.transform);
    CGPoint finalItem =
        [self offsetPointToParentCoordinates:updatedItem];
    return finalItem;
}
```

```
// Return the original frame without transform
- (CGRect)originalFrame
{
    CGAffineTransform currentTransform = self.transform;
    self.transform = CGAffineTransformIdentity;
    CGRect originalFrame = self.frame;
    self.transform = currentTransform;
    return originalFrame;
}
```

```
// These four methods return the positions of view elements
// with respect to the current transform
- (CGPoint)transformedTopLeft
{
    CGRect frame = self.originalFrame;
    CGPoint point = frame.origin;
    return [self pointInTransformedView:point];
}
```

```
- (CGPoint)transformedTopRight
{
    CGRect frame = self.originalFrame;
    CGPoint point = frame.origin;
    point.x += frame.size.width;
    return [self pointInTransformedView:point];
}
```

```
- (CGPoint)transformedBottomRight
{
    CGRect frame = self.originalFrame;
    CGPoint point = frame.origin;
    point.x += frame.size.width;
    point.y += frame.size.height;
    return [self pointInTransformedView:point];
}
```

```
- (CGPoint)transformedBottomLeft {
    CGRect frame = self.originalFrame;
    CGPoint point = frame.origin;
    point.y += frame.size.height;
    return [self pointInTransformedView:point];
}
```

```
// Determine if two views intersect, with respect to any
// active transforms
```

```
// After extending a line, determine which side of the half
// plane defined by that line, a point will appear
BOOL halfPlane(CGPoint p1, CGPoint p2, CGPoint testPoint) {
    CGPoint base = CGPointMake(p2.x - p1.x, p2.y - p1.y);
    CGPoint orthog = CGPointMake(-base.y, base.x);
    return (((orthog.x * (testPoint.x - p1.x)) +
             (orthog.y * (testPoint.y - p1.y))) >= 0);
}
```

```
// Utility test for testing view points against a proposed line
BOOL intersectionTest(CGPoint p1, CGPoint p2, UIView *aView) {
    BOOL t1Test = halfPlane(p1, p2, aView.transformedTopLeft);
    BOOL t2Test = halfPlane(p1, p2, aView.transformedTopRight);
    if (t1Test != t2Test) return YES;

    BOOL brTest = halfPlane(p1, p2, aView.transformedBottomRight);
    if (t1Test != brTest) return YES;

    BOOL blTest = halfPlane(p1, p2, aView.transformedBottomLeft);
    if (t1Test != blTest) return YES;

    return NO;
}
```

```
// Determine whether the view intersects a second view
// with respect to their transforms
```

```
- (BOOL)intersectsView:(UIView *)aView
{
    if (!CGRectIntersectsRect(self.frame, aView.frame)) return NO;

    CGPoint A = self.transformedTopLeft;
    CGPoint B = self.transformedTopRight;
    CGPoint C = self.transformedBottomRight;
    CGPoint D = self.transformedBottomLeft;

    if (intersectionTest(A, B, aView))
    {
        BOOL test = halfPlane(A, B, aView.transformedTopLeft);
        BOOL t1 = halfPlane(A, B, C);
        BOOL t2 = halfPlane(A, B, D);
        if ((t1 != test) && (t2 != test)) return NO;
    }

    if (intersectionTest(B, C, aView))
    {
        BOOL test = halfPlane(B, C, aView.transformedTopLeft);
        BOOL t1 = halfPlane(B, C, A);
        BOOL t2 = halfPlane(B, C, D);
        if ((t1 != test) && (t2 != test)) return NO;
    }

    if (intersectionTest(C, D, aView))
    {
        BOOL test = halfPlane(C, D, aView.transformedTopLeft);
        BOOL t1 = halfPlane(C, D, A);
        BOOL t2 = halfPlane(C, D, B);
        if ((t1 != test) && (t2 != test)) return NO;
    }

    if (intersectionTest(D, A, aView))
    {
        BOOL test = halfPlane(D, A, aView.transformedTopLeft);
        BOOL t1 = halfPlane(D, A, B);
        BOOL t2 = halfPlane(D, A, C);
        if ((t1 != test) && (t2 != test)) return NO;
    }

    A = aView.transformedTopLeft;
    B = aView.transformedTopRight;
    C = aView.transformedBottomRight;
    D = aView.transformedBottomLeft;

    if (intersectionTest(A, B, self))
    {
        BOOL test = halfPlane(A, B, self.transformedTopLeft);
        BOOL t1 = halfPlane(A, B, C);
        BOOL t2 = halfPlane(A, B, D);
        if ((t1 == test) && (t2 == test)) return NO;
    }
    if (intersectionTest(B, C, self))
    {
        BOOL test = halfPlane(B, C, self.transformedTopLeft);
        BOOL t1 = halfPlane(B, C, A);
        BOOL t2 = halfPlane(B, C, D);
        if ((t1 == test) && (t2 == test)) return NO;
    }
    if (intersectionTest(C, D, self))
    {
        BOOL test = halfPlane(C, D, self.transformedTopLeft);
        BOOL t1 = halfPlane(C, D, A);
        BOOL t2 = halfPlane(C, D, B);
        if ((t1 == test) && (t2 == test)) return NO;
    }
    if (intersectionTest(D, A, self))
    {
        BOOL test = halfPlane(D, A, self.transformedTopLeft);
        BOOL t1 = halfPlane(D, A, B);
        BOOL t2 = halfPlane(D, A, C);
        if ((t1 == test) && (t2 == test)) return NO;
    }
    return YES;
}
```

## 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 4 章的文件夹。

## 显示和交互特性

除了物理屏幕布局外，`UIView` 类还提供了控制视图外观以及用户是否可以与之交互的属性。每个视图都使用一个透明度因子（alpha），其值介于不透明和透明之间。通过发出 `[myView setAlpha:value]` 或设置 `myView.alpha` 属性来调整此值，其中 alpha 值介于 0.0（完全透明）和 1.0（完全不透明）之间。这是淡入和淡出视图的一种极佳方式。使用 `hidden` 属性可以完全隐藏视图，且无需动画效果。

您可以为任何视图的背景分配颜色。例如，以下属性将您的视图设为红色：

```
myView.backgroundColor = [UIColor redColor];
```

此属性对不同视图类的影响方式各不相同，具体取决于这些视图是否包含遮挡背景的子视图。通过将视图的背景色设置为 clear（清除色），即可创建透明背景，如下所示：

```
myView.backgroundColor = [UIColor clearColor];
```

无论您是否能看到背景，每个视图都提供背景色属性。使用高亮度的对比色背景是直观可视化视图真实范围的好方法。当您对 iOS 开发还是新手时，为视图着色可以为您提供关于屏幕上什么存在、什么不存在以及每个组件位于何处的具体感知。

并非所有颜色都是纯色。`UIColor` 类允许您像使用纯色一样使用平铺图案。`colorWithPatternImage:` 方法返回一个由您提供的图案图像构建的 `UIColor` 实例。此方法有助于构建您可用于为视图着色的纹理。

`userInteractionEnabled` 属性控制用户是否可以触摸并与特定视图进行交互。对于大多数视图，此属性的默认值为 **YES**。对于 `UIImageView`，其默认值为 **NO**，这常常令初学者开发者感到困扰。他们通常将 `UIImageView` 用作背景，却不明白为什么他们的开关、文本输入框和按钮不起作用。请务必为任何需要接受触摸的视图启用此属性，无论是为其自身还是为其可能包含按钮、开关、选择器和其他控件的子视图启用。如果您发现某些项目似乎对触摸无响应，请检查该项目及其父级项的 `userInteractionEnabled` 属性值。

对于您在交互区域上层叠的任何仅显示视图，请禁用此属性。例如，要通过透明全屏视图显示非交互式覆盖层时钟，请将其 `userInteractionEnabled` 标志分配为 **NO** 来禁用其交互。这允许触摸穿透该视图并落入应用程序的实际交互区域下方。`userInteractionEnabled` 标志设置为 **NO** 的视图不仅停止该被标志的视图接收触摸；这些触摸还会继续穿过该视图到达任何底层视图。若要创建“请稍候”样式的阻挡器，请务必为您的覆盖层启用用户交互。这会捕获用户点击并防止用户访问该覆盖层背后的主要界面。

在过渡期间，您也可能希望禁用交互，以确保在视图动画播放过程中用户点击不会触发操作。不需要的触摸可能会造成问题，尤其是对于游戏和拼图。

## UIView 动画

`UIView` 动画是使用 iOS 作为开发平台的奇怪但美妙的优点之一。它使您在更新视图时能够创建视觉变化的动态表达，产生增强用户体验的平滑动画效果。最重要的是，这一切的发生并不需要您做太多工作。

