
顺时针变化为正；逆时针变化为负。每次触摸时该值都会累加，但可以重置；只需将控件的 value 属性重新赋值为 0.0。此属性不是 UIControl 实例的标准组成部分，尽管许多控件都使用值。

此配方通过从控件中心投射向量来计算用户变化。代码在手指移动时累加角度差，并相应地更新当前值。例如，绕触摸轮转三圈会根据移动方向在当前值上加 3 或减 3。

配方 2-7 中定义的这个基本轮控件跟踪触摸旋转，但除此之外几乎不做其他事情。最初的 iPod 滚动轮提供五个点击点：中心圆以及轮子的四个基本方位点。添加点击支持以及相关的类似按钮的事件支持（针对 UIControlEventTouchUpInside）留给你作为练习。

## 配方 2-7 构建触摸轮控件

```objc
@implementation ScrollWheel

// Layout the wheel
// (instancetype)initWithFrame:(CGRect)aFrame
{
    self = [super initWithFrame:aFrame];
    if (self)
    {
        // This control uses a fixed 200x200 sized frame
        CGRect f;
        f.origin = aFrame.origin;
        f.size = self.intrinsicContentSize;
        self.frame = f;

        // Add the touch wheel art
        UIImageView *imageView = [[UIImageView alloc]
        initWithImage:[UIImage imageNamed:@"wheel.png"]];
        [self addSubview:imageView];
    }
    return self;
}

- (BOOL)beginTrackingWithTouch:(UITouch *)touch
withEvent:(UIEvent *)event
{
    CGPoint point = [touch locationInView:self];

    // Center point of view in own coordinate system
    CGPoint centerPt = CGPointMake(self.bounds.size.width / 2.0f,
    self.bounds.size.height / 2.0f);

    // First touch must touch the gray part of the wheel
    if ([pointInsideRadius:point, centerPt.x, centerPt]) return NO;
    if ([pointInsideRadius:point, 30.0f, centerPt]) return NO;

    // Set the initial angle
    self.theta = getAngle([touch locationInView:self], centerPt);

    // Establish touch down
    [self sendActionsForControlEvents:UIControlEventTouchDown];
    return YES;
}

- (CGSize)intrinsicContentSize
{
    return CGSizeMake(200, 200);
}

- (BOOL)continueTrackingWithTouch:(UITouch *)touch
withEvent:(UIEvent *)event
{
    CGPoint point = [touch locationInView:self];
    // Center point of view in own coordinate system
    CGPoint centerPt = CGPointMake(self.bounds.size.width / 2.0f,
    self.bounds.size.height / 2.0f);
    // Touch updates
    if ([CGRectContainsPoint:self.bounds, point])
    [self sendActionsForControlEvents:
    UIControlEventTouchDragInside];
    else
    [self sendActionsForControlEvents:
    UIControlEventTouchDragOutside];
    // Float outside too far, with boundary of 50 pixels?
    if ([pointInsideRadius:point, centerPt.x + 50.0f, centerPt])
    return NO;
    float newtheta = getAngle([touch locationInView:self], centerPt);
    float dtheta = newtheta - self.theta;
    // correct for edge conditions
    int ntimes = 0;
    while ((ABS(dtheta) > 300.0f) && (ntimes++ < 4))
    {
        if (dtheta > 0.0f) {
            dtheta -= 360.0f;
        } else {
            dtheta += 360.0f;
        }
    }

    // Update current values
    self.value -= dtheta / 360.0f;
    self.theta = newtheta;

    // Send value changed alert
    [self sendActionsForControlEvents:UIControlEventValueChanged];

    return YES;
}

- (void)endTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event {
    // Test if touch ended inside or outside
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint(self.bounds, touchPoint)) {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpInside];
    } else {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpOutside];
    }
}

- (void)cancelTrackingWithEvent:(UIEvent *)event {
    // Cancel
    [self sendActionsForControlEvents:UIControlEventTouchCancel];
}

@end
```

### 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 2 章对应的文件夹。

## 配方：创建拉动控件

想象屏幕顶部有一根绳子。用力拉动它，它就会通过控件 target-action 机制敲响铃铛或以其他方式触发某种事件。例如，它可以展开一个次级视图、开始下载或开始视频播放。配方 2-8 构建一个类似丝带的控件。当交互（必须从“丝带”上方开始）向下拉动足够远以触发请求时，控件会更新客户端。之后丝带会自行卷回，为下一次交互做准备。

图 2-7 展示了此配方构建的控件，在此例中它附加在次级视图的底部。拉动会将视图带入到位，完成后将其移出屏幕。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_110_0.png)

图 2-7 丝带控件必须被拉动至少一段距离才会触发并卷回。每次成功都会向其 target-action 客户端发送值更改消息。

### 可发现性

在此配方中，让丝带交互可被发现是一项特别的挑战。用户可能不会立即将一个悬挂的红色形状与一个他们可以操作的控件联系起来。

开发者 Matthijs Hollemans 建议采用一种简单的方法来解决这一挑战。在用户与丝带交互之前，它会轻微摆动几次，每次摆动之间间隔几秒。摆动会吸引用户注意控件的性质，一旦用户正确掌握了控件样式，摆动就会停止。系统偏好设置可以覆盖重复应用使用时的此行为：¹

```objc
- (void)wiggle
{
    if (wiggleCount++ > 3) return;

    // Wiggle slightly
    [UIView animateWithDuration:0.25F animations:^{ 
        pullImageView.center = CGPointMake(
            pullImageView.center.x,
            pullImageView.center.y + 10.0F);
    } completion:^(BOOL finished){
        [UIView animateWithDuration:0.25F animations:^{
            pullImageView.center = CGPointMake(
                pullImageView.center.x,
                pullImageView.center.y - 10.0F);
        }];
    }];
}

// Repeat until the count is overridden or it wiggles 3 times
[self performSelector:@selector(wiggle)
        withObject:nil afterDelay:4.0F];
}
```

添加基于加速度计的运动是另一种将用户注意力吸引到不明显交互控件上的方法。开发者 Charles Choi 建议让丝带对设备运动做出轻微响应，为增强控件的可发现性提供了一种替代机制。

随着 iOS 7 引入运动效果，此类交互的实现已通过新的声明式 API 得到极大简化。如清单 2-1 所示，运动效果允许将设备中的加速度计事件与 UIKit 对象中的值关联起来。只需创建一个 `UIMotionEffect` 子类的实例（`UIInterpolatingMotionEffect` 是目前唯一由系统提供的选项），设置要在视图上修改的 `keyPath`，并将运动效果实例与目标视图关联起来。

### 清单 2-1 添加运动效果

```objc
-(void)startMotionEffects
{
    UIInterpolatingMotionEffect *motionEffectX =
    [[UIInterpolatingMotionEffect alloc]
     initWithKeyPath:@"center.x"
     type:UIInterpolatingMotionEffectTypeTiltAlongHorizontalAxis];
    UIInterpolatingMotionEffect *motionEffectY =
    [[UIInterpolatingMotionEffect alloc]
     initWithKeyPath:@"center.y"
     type:UIInterpolatingMotionEffectTypeTiltAlongVerticalAxis];
    motionEffectX.minimumRelativeValue = @-15.0;
    motionEffectX.maximumRelativeValue = @15.0;
    motionEffectY.minimumRelativeValue = @-15.0;
    motionEffectY.maximumRelativeValue = @15.0;
    motionEffectsGroup = [[UIMotionEffectGroup alloc] init];
    [motionEffectsGroup setMotionEffects:@[
    motionEffectX, motionEffectY]];
    [pullImageView addMotionEffect:motionEffectsGroup];
}
```

从 Apple 本身汲取灵感。Apple 在整个 iOS 中集成了可发现性提示，例如使用“滑动解锁”文本，通过简单动画提示如何滑动以及滑动什么。

### 测试触摸

配方 2-8 以两种方式限制交互。首先，用户必须触摸丝带美术资源内部才能开始交互。如果用户触摸丝带以外的任何位置，触摸会穿透，控件不会响应它，即使触摸可能始于控件的 frame 上方。其次，配方会针对丝带位图进行测试，以确保触摸始于美术资源的实心（非透明）部分。如图 2-7 所示，美术资源底部出现一个缺口。该缺口内的触摸不会启动跟踪序列。配方将触摸位置与美术资源中的像素进行比较。如果美术资源的透明度（alpha 级别）低于 85（约 67% 透明），触摸将无法与丝带连接。

此配方提供的示例代码不会测试拉伸后的美术资源。它假定美术资源与屏幕呈现之间是一对一关系。因此，如果你选择以任何方式调整此控件的大小，就必须放弃透明度测试，或将其调整为适用于拉伸后的美术资源。

一旦跟踪开始，美术资源会跟随触摸移动，随用户手指向上或向下拖动。在此配方中，如果此移动距离超过 75 点，控件就会触发。它会向客户端发送值更改事件。严格来说，此控件没有“值”，但 touch up inside 似乎与控件的操作方式不太匹配。
