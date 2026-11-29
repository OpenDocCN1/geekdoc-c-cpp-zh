

```objectivec
self.gestureRecognizers = @[panRecognizer];
}
return self;
}

- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Promote the touched view
    [self.superview bringSubviewToFront:self];

    // Remember original location
    previousLocation = self.center;
}

- (void)handlePan:(UIPanGestureRecognizer *)uigr
{
    CGPoint translation = [uigr translationInView:self.superview];
    self.center = CGPointMake(previousLocation.x + translation.x,
        previousLocation.y + translation.y);
}

@end
```

获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 1 章的文件夹。

## 配方：同时使用多个手势识别器

配方 1-3 建立在配方 1-2 中提出的想法之上，但存在几处不同。首先，它引入了多个并行工作的识别器。为了实现这一点，代码使用了三个独立的识别器——旋转、捏合和平移——并将它们全部添加到 DragView 的 gestureRecognizers 属性中。它为每个识别器分配 DragView 作为代理。这使得 DragView 能够实现 gestureRecognizer:shouldRecognizeSimultaneouslyWithGestureRecognizer: 代理方法，从而让这些识别器能够同时工作。在将返回 YES 的方法添加之前，每次只有一个识别器会负责处理。使用并行识别器允许你例如在响应用户的捏合手势时同时进行缩放和旋转。

### 注意

UITouch 对象存储了一个手势识别器数组。该数组中的项目代表接收所涉触控对象的每个识别器。当创建视图时未配备手势识别器，其响应者方法将接收具有空识别器数组的触控事件。

配方 1-3 扩展了视图的状态，以包括缩放和旋转实例变量。这些项目用于跟踪先前的变换值，并允许代码构建复合仿射变换。这些在配方 1-3 的 updateTransformWithOffset: 方法中建立的复合变换将平移、旋转和缩放结合为单一结果。与之前的配方不同，此配方使用变换统一地对对象应用更改，这是识别器的标准做法。

最后，此配方引入了手势识别的混合方法。代替向视图的识别器数组添加 UITapGestureRecognizer，配方 1-3 演示了如何添加配方 1-1 中使用的那种基本触控方法来捕获三击。在此示例中，三击会将视图重置为单位变换。这会撤销之前应用于视图的任何操作，并将其恢复为原始位置、方向和大小。如你所见，touches began、moved、ended 和 cancelled 方法与手势识别器回调无缝协作，这就是在此配方中包含此额外细节的原因。添加一个轻点识别器也会同样有效。

此配方展示了使用手势识别器与触控交互的简洁性。

## 配方 1-3 并行识别手势

```objectivec
@interface DragView : UIImageView <UIGestureRecognizerDelegate>
@end

@implementation DragView
{
    CGFloat tx; // x translation
    CGFloat ty; // y translation
    CGFloat scale; // zoom scale
    CGFloat theta; // rotation angle
}

- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Promote the touched view
    [self.superview bringSubviewToFront:self];

    // initialize translation offsets
    tx = self.transform.tx;
    ty = self.transform.ty;
    scale = self.scaleX;
    theta = self.rotation;
}
```

```objectivec
- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    UITouch *touch = [touches anyObject];
    if (touch.tapCount == 3)
    {
        // Reset geometry upon triple-tap
        self.transform = CGAffineTransformIdentity;
        tx = 0.0f; ty = 0.0f; scale = 1.0f; theta = 0.0f;
    }
}
```

```objectivec
- (void)touchesCancelled:(NSSet *)touches withEvent:(UIEvent *)event
{
    [self touchesEnded:touches withEvent:event];
}
```

```objectivec
- (void)updateTransformWithOffset:(CGPoint)translation
{
    // Create a blended transform representing translation,
    // rotation, and scaling
    self.transform = CGAffineTransformMakeTranslation(
        translation.x + tx, translation.y + ty);
    self.transform = CGAffineTransformRotate(self.transform, theta);
    // Guard against scaling too low, by limiting the scale factor
    if (self.scale > 0.5f)
    {
        self.transform = CGAffineTransformScale(self.transform, scale, scale);
    }
    else
    {
        self.transform = CGAffineTransformScale(self.transform, 0.5f, 0.5f);
    }
}
```

```objectivec
- (void)handlePan:(UIPanGestureRecognizer *)uigr
{
    CGPoint translation = [uigr translationInView:self.superview];
    [self updateTransformWithOffset:translation];
}
```

```objectivec
- (void)handleRotation:(UIRotationGestureRecognizer *)uigr
{
    theta = uigr.rotation;
    [self updateTransformWithOffset:CGPointZero];
}
```

```objectivec
- (void)handlePinch:(UIPinchGestureRecognizer *)uigr
{
    scale = uigr.scale;
    [self updateTransformWithOffset:CGPointZero];
}
```

```objectivec
- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer
shouldRecognizeSimultaneouslyWithGestureRecognizer:
(UIGestureRecognizer *)otherGestureRecognizer
{
    return YES;
}
```

```objectivec
- (instancetype)initWithImage:(UIImage *)image
{
    // Initialize and set as touchable
    self = [super initWithImage:image];
    if (self)
    {
        self.userInteractionEnabled = YES;

        // Reset geometry to identities
        self.transform = CGAffineTransformIdentity;
        tx = 0.0f; ty = 0.0f; scale = 1.0f; theta = 0.0f;

        // Add gesture recognizer suite
        UIRotationGestureRecognizer *rot =
        [[UIRotationGestureRecognizer alloc]
        initWithTarget:self
        action:@selector(handleRotation:)];
        UIPinchGestureRecognizer *pinch =
        [[UIPinchGestureRecognizer alloc]
        initWithTarget:self
        action:@selector(handlePinch:)];
        UIPanGestureRecognizer *pan =
        [[UIPanGestureRecognizer alloc]
        initWithTarget:self
        action:@selector(handlePan:)];

        self.gestureRecognizers = @[rot, pinch, pan];
        for (UIGestureRecognizer *recognizer
        in self.gestureRecognizers)
        recognizer.delegate = self;
    }
    return self;
}
@end
```

## 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 1 章的文件夹。

## 解决手势冲突

当需要同时识别多种类型的手势时，可能会出现手势冲突。例如，当你需要同时识别单击和双击时会发生什么？即使用户打算输入双击，单击识别器是否应在第一次点击时触发？还是应该等待，只有当明确知道用户不打算添加第二次点击后才响应？iOS SDK 允许你在代码中考虑这些冲突。

你的类可以指定一个手势必须失败才能使另一个手势成功。通过调用 requireGestureRecognizerToFail: 来实现这一点。这个手势识别器方法接受一个参数，即另一个手势识别器。此调用在两个手势识别器之间创建了一种依赖关系。为了使第一个手势触发，第二个手势必须失败。如果第二个手势被识别，第一个手势将不会触发。

iOS 7 引入了新的 API，通过手势识别器代理和子类提供更大的灵活性来定义运行时失败条件。你实现 gestureRecognizer:shouldRequireFailureOfGestureRecognizer: 和 gestureRecognizer:shouldBeRequiredToFailByGestureRecognizer:。在识别器代理中以及在子类中的 shouldRequireFailureOfGestureRecognizer: 和 shouldBeRequiredToFailByGestureRecognizer: 中实现。

每个方法返回一个布尔结果。肯定的响应要求方法指定的失败条件发生，手势才能成功。这些 UIGestureRecognizer 代理方法由识别器在每次识别尝试时调用一次，并可以设置在跨视图层级的识别器之间，而子类中提供的实现可以定义类范围的失败要求。

在现实生活中，失败要求通常意味着识别器会添加延迟，直到它能够确定依赖的识别器已失败。它会等到第二种手势不再可能时为止。只有那时，第一个识别器才会完成。如果你同时识别单击和双击，应用程序会在第一次点击后稍等片刻。如果没有第二次点击发生，单击将触发。否则，双击将触发，但两者不会同时触发。

你的 GUI 响应会因适应此变化而变慢。你的单击响应会变得稍微滞后。这是因为在时间流逝之前，没有办法知道第二次点击是否即将到来。你应该避免在对用户体验至关重要的即时响应场景中使用这两种类型的识别器。相反，尝试设计那些单击意味着“立即执行某些操作”的情境，避免在这种模式下要求两种手势。

别忘了你可以随时添加、移除和禁用手势识别器。单击可能会将你的界面引导到一个需要进一步区分单击和双击的地方。当退出该模式时，你可以禁用或移除双击识别器以恢复更好的单击识别。此类调整可以将界面减速限制在绝对需要的地方。

