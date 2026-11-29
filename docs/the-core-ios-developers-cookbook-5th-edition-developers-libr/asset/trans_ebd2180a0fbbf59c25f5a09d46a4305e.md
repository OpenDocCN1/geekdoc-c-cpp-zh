

```objective-c
// UIGestureRecognizers receive touches before the view to which
// the touch was hit-tested.
// (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    [super touchesBegan:touches withEvent:event];

    if (touches.count > 1)
    {
        self.state = UIGestureRecognizerStateFailed;
        return;
    }

    points = [NSMutableArray array];
    firstTouchDate = [NSDate date];
    UITouch *touch = [touches anyObject];
    [points addObject:[NSValue valueWithCGPoint:
        [touch locationInView:self.view]]];
}

- (void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event
{
    [super touchesMoved:touches withEvent:event];
    UITouch *touch = [touches anyObject];
    [points addObject:[NSValue valueWithCGPoint:
        [touch locationInView:self.view]]];
}

- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    [super touchesEnded:touches withEvent:event];
    BOOL detectionSuccess = IGRectEqualToRect(CGRectZero,
        testForCircle(points, firstTouchDate));
    if (detectionSuccess)
    {
        self.state = UIGestureRecognizerStateRecognized;
    }
    else
    {
        self.state = UIGestureRecognizerStateFailed;
    }
}
```

## 获取本示例的代码

要找到本示例的完整示例项目，请将浏览器指向 [https://github.com/enca/iOS-7-Cookbook](https://github.com/enca/iOS-7-Cookbook)，然后进入第 1 章对应的文件夹。

## 示例：从滚动视图中拖拽

iOS 丰富的手势识别器集合并不总能完全实现你所期望的效果。这里有一个例子。设想一个水平滚动的视图，其中填充着一个个并排排列的图像视图，你可以左右滚动以查看整个集合。现在，设想你希望能够把这些项目从该视图中拖出来，添加到滚动区域正下方的空间中。要做到这一点，你需要识别这些子视图上的向下触摸（也就是与滚动方向正交的方向）。

这正是开发者 Alex Hosgrove 在尝试构建一个大致相当于一套冰箱磁贴字母的应用时遇到的难题。用户可以把那些字母向下拖入一个工作区，然后摆弄和排列他们选中的项目。这个场景有两个挑战。第一，每个触摸归谁所有？第二，向下触摸被识别之后会发生什么？

滚动视图及其子视图都对每个触摸拥有各自的关注点。向下手势应当生成新的对象；横向手势则应当平移滚动视图。触摸必须被共享，才能让滚动视图及其子视图都能响应用户交互。这个问题可以通过使用手势代理来解决。

手势代理允许你添加同时识别，使两个识别器能够同时工作。你可以通过声明一个协议（UIGestureRecognizerDelegate）并添加一个简单的代理方法来加入这种行为：

```objective-c
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer
shouldRecognizeSimultaneouslyWithGestureRecognizer:
(UIGestureRecognizer *)otherGestureRecognizer
{
    return YES;
}
```

你无法为滚动视图重新指定手势代理，因此你必须把这个代理重写添加到滚动视图子视图的实现中。

第二个问题，即如何把轻扫转换为拖拽，可以通过考虑整个触摸生命周期来解决。每个创建新对象的触摸起初是一个定向拖拽，但在新视图创建之后就变成了平移。这里平移识别器比轻扫识别器更合适，因为轻扫识别器的生命周期在识别完成的那一刻就结束了。

为了实现这一点，示例 1-12 在内置手势检测之外手动添加了这种定向移动检测。最终，这种跳出常规框框的做法带来了重大的编码收益。这是因为一旦轻扫被检测到，底层的平移手势识别器会继续工作。这使得用户可以持续移动被轻扫的对象，而无需抬起手指并重新触摸该对象。

示例 1-12 中的实现会检测向下移动至少 16 个垂直像素、且向任一侧偏移不超过 12 个像素的轻扫。当这段代码检测到向下轻扫时，它会向屏幕添加一个新的 DragView（本章前面使用过的同一个类），并允许它在剩余的平移手势交互过程中跟随触摸。

在识别完成的那一刻，该类将自己标记为已处理该轻扫（gestureWasHandled），并在平移事件持续期间禁用滚动视图。这让子视图完全掌控正在进行的平移手势，而滚动视图不会再对后续的触摸移动做出反应。

## 示例 1-12 将项目从滚动视图中拖出

```objective-c
@implementation DragView

#define DX(pl, p2)      (p2.x - pl.x)
#define DY(pl, p2)      (p2.y - pl.y)

const NSInteger kSwipeDragMin = 16;
const NSInteger kDragLimitMax = 12;

// Categorize swipe types
typedef enum {
    TouchUnknown,
    TouchSwipeLeft,
    TouchSwipeRight,
    TouchSwipeUp,
    TouchSwipeDown,
} SwipeTypes;

@implementation PullView

// Create a new view with an embedded pan gesture recognizer
- (instancetype)initWithImage:(UIImage *)anImage
{
    self = [super initWithImage:anImage];
    if (self) {
        self.userInteractionEnabled = YES;
        UIPanGestureRecognizer *pan =
        [[UIPanGestureRecognizer alloc] initWithTarget:self
                                                action:@selector(handlePan:)];
        pan.delegate = self;
        self.gestureRecognizers = @[pan];
    }
}

// Allow simultaneous recognition
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer
shouldRecognizeSimultaneouslyWithGestureRecognizer:
(UIGestureRecognizer *)otherGestureRecognizer
{
    return YES;
}

// Handle pans by detecting swipes
- (void)handlePan:(UIPanGestureRecognizer *)uigr
{
    // Only deal with scroll view supervisors
    if (![self.superview isKindOfClass:[UIScrollView class]]) return;

    // Extract supervisors
    UIView *supersuper = self.superview.superview;
    UIScrollView *scrollView = (UIScrollView *) self.superview;

    // Calculate location of touch
    CGPoint touchLocation = [uigr locationInView:supersuper];

    // Handle touch based on recognizer state
    if (uigr.state == UIGestureRecognizerStateBegan)
    {
        // Initialize recognizer
        gestureWasHandled = NO;
        pointCount = 1;
        startPoint = touchLocation;
    }

    if (uigr.state == UIGestureRecognizerStateChanged)
    {
        pointCount++;

        // Calculate whether a swipe has occurred
        float dx = DX(touchLocation, startPoint);
        float dy = DY(touchLocation, startPoint);

        BOOL finished = YES;
        if ((dx > kSwipeDragMin) && (ABS(dy) < kDragLimitMax))
            touchtype = TouchSwipeLeft;
        else if ((-dx > kSwipeDragMin) && (ABS(dy) < kDragLimitMax))
            touchtype = TouchSwipeRight;
        else if ((dy > kSwipeDragMin) && (ABS(dx) < kDragLimitMax))
            touchtype = TouchSwipeUp;
        else if ((-dy > kSwipeDragMin) && (ABS(dx) < kDragLimitMax))
            touchtype = TouchSwipeDown;
        else
            finished = NO;
    }

    // If unhandled and a downswipe, produce a new draggable view
    if ((gestureWasHandled == NO) && finished && (touchtype == TouchSwipeDown))
    {
        dragView = [[DragView alloc] initWithImage:self.image];
        dragView.center = touchLocation;
        [supersuper addSubview:dragView];
        scrollView.scrollEnabled = NO;
        gestureWasHandled = YES;
    }
    else if (gestureWasHandled)
    {
        // allow continued dragging after detection
        dragView.center = touchLocation;
    }
}

if (uigr.state == UIGestureRecognizerStateEnded)
{
    // ensure that the scroll view returns to scrollable
    if (gestureWasHandled)
        scrollView.scrollEnabled = YES;
}
}
@end
```

## 获取本示例的代码

要找到本示例的完整示例项目，请将浏览器指向 [https://github.com/erica/iOS-7-Cookbook](https://github.com/erica/iOS-7-Cookbook)，然后进入第 1 章对应的文件夹。

## 示例：实时触摸反馈

你有没有需要为 iOS 应用录制演示视频的时候？这里面总免不了要做出妥协。要么你用一台俯拍相机，却要对付反光和用户的手挡住屏幕的问题；要么你使用像 Reflection（[http://reflectionapp.com](http://reflectionapp.com)）这样的工具，但你只能看到 iOS 设备屏幕上直接显示的内容。这些应用录屏缺少任何关于用户触摸和视觉焦点的指示。

示例 1-13 提供了一组简单的类（称为 TOUCHKit），它们为演示用途提供一个实时触摸反馈层。有了它，你既能看到正在录制的屏幕，也能看到产生你试图展示的那些交互的触摸。它提供了一种方式，让你的应用既能以正常方式编译部署，也能以演示方式编译部署。你无需改动核心应用就能使用它。它被设计成通过一个开关来工作，为每种用途提供相应的构建版本。

为了演示这一点，示例 1-13 中展示的代码与一个标准的 Apple 演示一起打包在示例代码仓库中。这展示了你可以如何把这个工具包整合进几乎任何标准应用中。

