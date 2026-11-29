
## 示例 7-7 创建视图控制器容器

```
- (void)viewDidDisappear:(BOOL)animated
{
    [super viewDidDisappear:animated];
    if (controllers.count < 1)
    {
        NSLog(@"Error: No root view controller");
        return;
    }

    // Clean up the child view controller
    UIViewController *currentController = [(UIViewController *)controllers[0]];
    [currentController willMoveToParentViewController:nil];
    [currentController.view removeFromSuperview];
    [currentController removeFromParentViewController];
}
```

```
- (void)flip:(id)sender
{
    // Please call only with two controllers
    if (controllers.count < 2) return;

    // Determine which item is front, which is back
    UIViewController *front = [(UIViewController *)controllers[0]];
    UIViewController *back = [(UIViewController *)controllers[1]];

    // Select the transition direction
    UIViewAnimationOptions transition = reversedOrder ?
        UIViewAnimationOptionTransitionFlipFromLeft :
        UIViewAnimationOptionTransitionFlipFromRight;

    // Hide the info button until after the flip
    infoButton.alpha = 0.0f;

    // Prepare the front for removal, the back for adding
    [front willMoveToParentViewController:nil];
    [self addChildViewController:back];

    // Perform the transition
    [self transitionFromViewController:front
                      toViewController:back
                                  duration:0.5f
                                   options:transition
                                animations:nil
                                completion:^(BOOL done) {
        // Bring the info button back into view
        [self.view bringSubviewToFront:infoButton];
        [UIView animateWithDuration:0.3f animations:^{
            infoButton.alpha = 1.0f;
        }];
    }];

    // Finish up transition
    [front removeFromParentViewController];
    [back didMoveToParentViewController:self];

    reversedOrder = !reversedOrder;
    controllers = @[back, front];
}
```

```
- (void)viewWillAppear:(BOOL)animated
{
    [super viewWillAppear:animated];

    if (controllers.count < 1)
    {
        NSLog(@"Error: No root view controller");
        return;
    }

    UIViewController *front = controllers[0];
    UIViewController *back = nil;
    if (controllers.count > 1) back = controllers[1];

    [self addChildViewController:front];
    [self.view addSubview:front.view];
    [front didMoveToParentViewController:self];

    // Check for presentation and for *flippability*
    BOOL isPresented = self.isBeingPresented;

    // Clean up instance if re-use
    if (navBar || infoButton)
    {
        [navBar removeFromSuperview];
        [infoButton removeFromSuperview];
        navBar = nil;
    }

    // When presented, add a custom navigation bar.
    // iPhone navbar height must consider status bar.
    CGFloat navbarHeight = IS_IPHONE ? 64.0 : 44.0;
    if (isPresented)
    {
        navBar = [[UINavigationBar alloc] init];
        [self.view addSubview:navBar];
        PREF_CONSTRAINTS(navBar);
        ALIGN_VIEW_TOP(self.view, navBar);
        ALIGN_VIEW_LEFT(self.view, navBar);
        ALIGN_VIEW_RIGHT(self.view, navBar);
        CONSTRAINT_HEIGHT(navBar, navbarHeight);
    }

    // Right button is Done when VC is presented
    self.navigationItem.leftBarButtonItem = nil;
    self.navigationItem.rightBarButtonItem = isPresented ?
        SYSBARBUTTON(UIBarButtonSystemItemDone, @selector(done:)) : nil;

    // Populate the navigation bar
    if (navBar)
        [navBar setItems:@[self.navigationItem] animated:NO];

    // Size the child VC view(s)
    CGFloat verticalOffset = (navBar == nil) ? navbarHeight : 0.0f;
    CGRect destFrame = CGRectMake(0.0f, verticalOffset,
                                  self.view.frame.size.width,
                                  self.view.frame.size.height - verticalOffset);
    front.view.frame = destFrame;
    back.view.frame = destFrame;

    // Set up info button
    if (controllers.count < 2) return; // our work is done here

    // Create the "i" button
    infoButton = [UIButton buttonWithType:UIButtonTypeInfoLight];
    infoButton.tintColor = [UIColor whiteColor];
    [infoButton addTarget:self action:@selector(flip:)
         forControlEvents:UIControlEventTouchUpInside];

    // Place "i" button at bottom right of view
    [self.view addSubview:infoButton];
    PREF_CONSTRAINTS(infoButton);
    ALIGN_VIEW_RIGHT_CONSTANT(self.view, infoButton,
                              -infoButton.frame.size.width);
    ALIGN_VIEW_BOTTOM_CONSTANT(self.view, infoButton,
                               -infoButton.frame.size.height);
}
@end
```

### 获取此示例的代码

要找到此示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 7 章对应的文件夹。

## 示例：Segue（转场）

当你使用 Storyboard 时，IB 提供了一组标准 segue，用于在视图控制器之间进行转场。随着自定义容器的出现，还有它们的“小兄弟”——自定义 segue。正如标签栏控制器和导航控制器为子视图控制器之间的转场提供了独特方式一样，你也可以构建自定义 segue，来定义专属于你的类的转场动画。

IB 对带有自定义 segue 的自定义容器支持不多，因此目前最好用代码来实现 segue 呈现。下面展示如何实现将视图控制器移动到新视图的代码：

```
// Informal custom delegate method
- (void)segueDidComplete
{
    // Retrieve the two vc's
    UIViewController *source = [childControllers objectAtIndex:vcIndex];
    UIViewController *destination = [childControllers objectAtIndex:nextIndex];

    // Reparent as needed
    [destination didMoveToParentViewController:self];
    [source removeFromParentViewController];

    // Update the bookkeeping
    vcIndex = nextIndex;
    pageControl.currentPage = vcIndex;
}
```

```
// Transition to new view using custom segue
- (void)switchToView:(int)newIndex goingForward:(BOOL)goesForward
{
    if (vcIndex == newIndex) return;
    nextIndex = newIndex;

    // Segue to the new controller
    UIViewController *source = [childControllers objectAtIndex:vcIndex];
    UIViewController *destination = [childControllers objectAtIndex:newIndex];

    // Start the reparenting process
    [source willMoveToParentViewController:nil];
    [self addChildViewController:destination];

    RotatingSegue *segue = [[RotatingSegue alloc] initWithIdentifier:@"segue"
                                                              source:source
                                                         destination:destination];
    segue.goesForward = goesForward;
    segue.delegate = self;
    [segue perform];
}
```

在这里，代码识别源子控制器和目标子控制器，构建一个 segue，设置其参数，并让它执行。该自定义 segue 在完成时会回调一个非正式委托方法。示例 7-8 展示了如何构建 segue。在这个例子中，它创建了一个旋转立方体效果，从一个视图移动到下一个视图。图 7-6 展示了 segue 的实际效果。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_337_0.png)

图 7-6 自定义 segue 允许你为自定义容器创建视觉隐喻。示例 7-8 构建了一个视图控制器的“立方体”，可以在它们之间旋转切换。每个控制器上的开关会将图形的 alpha 值从半透明更新为不透明，然后再恢复。

segue 的 goesForward 属性决定旋转是围绕虚拟立方体向右还是向左移动。尽管这个例子使用了四个视图控制器，但正如你在布局子视图控制器的代码中所见，这是隐喻的限制，而不是代码本身的限制；代码可以支持任意数量的子控制器。你同样可以轻松地构建三面或七面展示，不过这样做会违背与用户之间隐含的“现实”契约。要增加（或减少）面数，你应该调整 segue 中的动画几何，使其偏离立方体，以适配你的虚拟 n 面体。

## 示例 7-8 创建自定义视图控制器 Segue

```
@implementation RotatingSegue
{
    CALayer *transformationLayer;
    UIView __weak *hostView;
}

// Return a shot of the given view
- (UIImage *)screenShot:(UIView *)aView
{
    // Arbitrarily dims to 40%. Adjust as desired.
    UIGraphicsBeginImageContextWithOptions(hostView.frame.size, NO, 0.0f);
    [aView.layer renderInContext:UIGraphicsGetCurrentContext()];
    UIImage *image = UIGraphicsGetImageFromCurrentImageContext();
    CGContextSetRGBFillColor(UIGraphicsGetCurrentContext(), 0, 0, 0, 0.4f);
    CGContextFillRect(UIGraphicsGetCurrentContext(), hostView.frame);
    UIGraphicsEndImageContext();
    return image;
}

// Return a layer with the view contents
- (CALayer *)createLayerFromView:(UIView *)aView transform:(CATransform3D)transform
{
    CALayer *imageLayer = [CALayer layer];
    imageLayer.anchorPoint = CGPointMake(1.0f, 1.0f);
    imageLayer.frame = (CGRect){{.size = hostView.frame.size}};
    imageLayer.transform = transform;
    UIImage *shot = [self screenShot:aView];
    imageLayer.contents = (__bridge id)shot.CGImage;

    return imageLayer;
}
```
