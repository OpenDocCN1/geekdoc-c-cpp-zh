

## 启用触摸反馈

通过开启 TOUCHKit 功能即可添加触摸反馈，而无需改变你的正常代码。要启用 TOUCHKit，你只需设置一个标志位，进行编译，并使用该构建版本进行演示，其中包含触摸叠加层。对于 App Store 部署，你禁用该标志。应用程序将恢复其正常行为，且无需担心存在任何 App Store 不安全的调用：

```
#define USES_TOUCHKit 1
```

本配方假设你正在使用具有单个主窗口的标准应用程序。编译后，该工具包会用一个自定义类替换该窗口，该类会捕获并复制所有触摸，从而允许你的应用程序向用户显示触摸气泡反馈。

你需要在代码层面进行一个关键但非常小的更改。在你的应用程序委托类中，你需要定义在构建 iOS 屏幕时要使用的 `WINDOW_CLASS`：

```
#if USES_TOUCHKit
#import "TOUCHKitView.h"
#import "TOUCHOverlayWindow.h"
#define WINDOW_CLASS TOUCHOverlayWindow
#else
#define WINDOW_CLASS UIWindow
#endif
```

然后，你不再声明 UIWindow，而是使用通过切换开关设置的那个类：

```
WINDOW_CLASS *window;
```

```
window = [[WINDOW_CLASS alloc]
initWithFrame:[[UIScreen mainScreen] bounds]];
```

从这里开始，你可以像往常一样设置窗口的 rootViewController。

### 拦截和转发触摸事件

此叠加层的关键在于拦截触摸事件，在正常界面之上创建浮动展示层，然后将这些事件转发给你的应用程序。TOUCHKit 视图位于你的界面之上。自定义窗口类捕获用户触摸事件并将其作为圆圈在 TOUCHKit 视图中呈现。然后，它将这些事件转发出去，就好像用户正在与正常的 UIWindow 进行交互一样。为了实现这一点，本配方使用了事件转发。

事件转发是通过调用次级事件处理程序实现的。TOUCHOverlayWindow 类重写了 UIWindow 的 sendEvent: 方法以强制绘制触摸，然后调用其父类实现将控制权返回给正常的响应者链。

以下实现摘自 Apple 的 iOS 事件处理指南。它收集与当前事件关联的所有触摸，从而允许多点触控以及单点触控交互；将它们分发到 TOUCHKit 视图层；然后通过正常的 UIWindow sendEvent: 实现将它们重定向到窗口：

```objective-c
@implementation TOUCHOverlayWindow
- (void)sendEvent:(UIEvent *)event
{
    // 收集触摸
    NSSet *touches = [event allTouches];
    NSMutableSet *began = nil;
    NSMutableSet *moved = nil;
    NSMutableSet *ended = nil;
    NSMutableSet *cancelled = nil;

    // 按阶段对触摸进行排序以进行事件分发
    for (UITouch *touch in touches) {
        switch ([touch phase]) {
            case UITouchPhaseBegan:
                if (!began) began = [NSMutableSet set];
                [began addObject:touch];
                break;
            case UITouchPhaseMoved:
                if (!moved) moved = [NSMutableSet set];
                [moved addObject:touch];
                break;
            case UITouchPhaseEnded:
                if (!ended) ended = [NSMutableSet set];
                [ended addObject:touch];
                break;
            case UITouchPhaseCancelled:
                if (!cancelled) cancelled = [NSMutableSet set];
                [cancelled addObject:touch];
                break;
            default:
                break;
        }
    }

    // 创建伪事件分发
    if (began)
        [[TOUCHKitView sharedInstance] touchesBegan:began withEvent:event];
    if (moved)
        [[TOUCHKitView sharedInstance] touchesMoved:moved withEvent:event];
    if (ended)
        [[TOUCHKitView sharedInstance] touchesEnded:ended withEvent:event];
    if (cancelled)
        [[TOUCHKitView sharedInstance] touchesCancelled:cancelled withEvent:event];

    // 调用正常处理器以默认响应者链
    [super sendEvent:event];
}
@end
```

## 实现 TOUCHKit 叠加视图

TOUCHKit 叠加层是一个单一的透明 UIView 单例。它在应用程序首次请求其共享实例时创建，并且该调用会将其添加到应用程序的关键窗口中。叠加层的用户交互标志被禁用，允许触摸在通过标准的 began/moved/ended/cancelled 事件回调处理这些触摸后，继续穿过叠加层并经过响应者链。

触摸处理事件在每个触摸点绘制一个圆圈，并创建一个指向触摸的强指针，直到该绘制完成。配方 1-13 详细说明了处理该功能的回调和绘制方法。

## 配方 1-13 创建触摸反馈叠加视图

```objective-c
@implementation TOUCHKitView
{
    NSSet *touches;
    UIImage *fingers;
}

+ (instancetype)sharedInstance
{
    // 如果共享实例尚不存在，则创建它
    if (!sharedInstance)
    {
        sharedInstance = [[self alloc] initWithFrame:CGRectZero];
    }

    // 将其父级设置为关键窗口
    if (!sharedInstance.superview)
    {
        UIWindow *keyWindow = [[UIApplication sharedApplication] keyWindow];
        sharedInstance.frame = keyWindow.bounds;
        [keyWindow addSubview:sharedInstance];
    }

    return sharedInstance;
}

// 如果你想覆盖默认的 touchColor，可以这样做
- (instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self)
    {
        self.backgroundColor = [UIColor clearColor];
        self.userInteractionEnabled = NO;
        self.multipleTouchEnabled = YES;
        touchColor = [[UIColor whiteColor] colorWithAlphaComponent:0.5f];
        touches = nil;
    }
    return self;
}

// 基本触摸处理
- (void)touchesBegan:(NSSet *)theTouches withEvent:(UIEvent *)event
{
    touches = theTouches;
    [self setNeedsDisplay];
}

- (void)touchesMoved:(NSSet *)theTouches withEvent:(UIEvent *)event
{
    touches = theTouches;
    [self setNeedsDisplay];
}

- (void)touchesEnded:(NSSet *)theTouches withEvent:(UIEvent *)event
{
    touches = nil;
    [self setNeedsDisplay];
}

// 交互式绘制触摸
- (void)drawRect:(CGRect)rect
{
    // 清除
    CGContextRef context = UIGraphicsGetCurrentContext();
    CGContextClearRect(context, self.bounds);

    // 填充透明
    [[UIColor clearColor] set];
    CGContextFillRect(context, self.bounds);

    float size = 25.0f; // 基于 44.0f 标准触摸点

    for (UITouch *touch in touches)
    {
        // 创建背景框架
        [[UIColor darkGrayColor] colorWithAlphaComponent:0.5f] set];
        CGPoint aPoint = [touch locationInView:self];
        CGContextAddEllipseInRect(context,
                                  CGRectMake(aPoint.x - size, aPoint.y - size, 2 * size, 2 * size));
        CGContextFillPath(context);

        // 绘制前景触摸
        float dsize = 1.0f;
        [touchColor set];
        aPoint = [touch locationInView:self];
        CGContextAddEllipseInRect(context,
                                  CGRectMake(aPoint.x - size - dsize, aPoint.y - size - dsize,
                                             2 * (size - dsize), 2 * (size - dsize)));
        CGContextFillPath(context);
    }

    // 使用后重置触摸
    touches = nil;
}
@end
```

## 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并转到第 1 章的文件夹。

## 配方：向视图添加菜单

`UIViewController` 类允许你为任何充当第一响应者的项目添加弹出菜单。通常，菜单与文本视图和文本字段一起使用，使用户能够选择、复制和粘贴。菜单还提供了一种为交互元素（如本章中使用的各种小拖拽视图）添加操作的方式。图 1-6 显示了一个自定义菜单。在配方 1-14 中，此菜单在长按花朵后显示。这些操作将放大、旋转或隐藏相关的拖拽视图。

本配方演示了如何检索共享菜单控制器并为其分配项目。设置菜单的目标矩形（通常是呈现该菜单的视图的边界），调整菜单的箭头方向，并使用你的更改更新菜单。现在可以将菜单设置为可见状态。

菜单项使用标准的 target-action 回调，但你不能直接分配目标。它们的目标始终是第一响应者视图。本配方省略了 canPerformAction:withSender: 响应者检查，但如果你

