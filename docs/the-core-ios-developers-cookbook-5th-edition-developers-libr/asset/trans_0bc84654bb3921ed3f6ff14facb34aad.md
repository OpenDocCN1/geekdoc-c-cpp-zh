
处理程序会测量当前的作用力。由定时器例程负责随时间推移通过改变蝴蝶的 frame 来将这些作用力施加到蝴蝶上。以下是需要记住的一些要点：

-   只要作用力的方向保持不变，蝴蝶就会加速。它的速度会增加，并根据 x 或 y 方向上的加速力程度进行缩放。

-   tick 例程由定时器调用，通过将速度向量加到蝴蝶的原点上移动蝴蝶。

-   蝴蝶的活动范围是有界的。因此当它碰到边缘时，就会停止沿该方向移动。这能让蝴蝶始终保持在屏幕上。tick 方法会检查边界条件。例如，如果蝴蝶碰到垂直边缘，它仍然可以水平移动。

-   蝴蝶会重新定向自身，使其始终“向下”坠落。这是通过在 tick 方法中应用简单的旋转变换实现的。在 frame 或 center 偏移之外使用变换时要小心。务必在应用偏移之前重置数学计算，然后重新应用任何角度变化。如果不这样做，可能会导致你的 frame 意外地放大、缩小或扭曲。

## 设置与拆除

Recipe 14-4 中的 establishMotionManager 和 shutDownMotionManager 方法使你的应用程序能够按需启动和关闭运动管理器。这些方法会在应用程序变为活动状态以及挂起时由应用程序委托调用：

```
- (void)applicationWillResignActive:(UIApplication *)application
{
    [tbcv shutDownMotionManager];
}

- (void)applicationDidBecomeActive:(UIApplication *)application
{
    [tbcv establishMotionManager];
}
```

这些方法提供了一种简洁的方式，可根据当前应用程序状态关闭和恢复运动服务。

> **注意** 定时器在其原生状态下不使用基于 block 的 API。如果你更想在定时器中使用 block 而不是回调，请查看 GitHub 以找到实现此功能的代码。

## Recipe 14-4 根据加速度计反馈滑动屏幕对象

```
@implementation TestBedViewController
```

```
- (void)tick
{
    butterfly.transform = CGAffineTransformIdentity;
    // Move the butterfly according to the current velocity vector
    CGRect rect = CGRectOffset(butterfly.frame, xVelocity, 0.0f);
    if (CGRectContainsRect(self.view.bounds, rect))
        butterfly.frame = rect;
    rect = CGRectOffset(butterfly.frame, 0.0f, yVelocity);
    if (CGRectContainsRect(self.view.bounds, rect))
        butterfly.frame = rect;
    butterfly.transform =
        CGAffineTransformMakeRotation(mostRecentAngle - M_PI_2);
}
```

```
- (void)shutDownMotionManager
{
    NSLog(@"Shutting down motion manager");
    [motionManager stopAccelerometerUpdates];
    motionManager = nil;
    [timer invalidate];
    timer = nil;
}
```

```
- (void)establishMotionManager
{
    if (motionManager)
        [self shutDownMotionManager];
    NSLog(@"Establishing motion manager");
    // Establish the motion manager
    motionManager = [[CMMotionManager alloc] init];
    if (motionManager.accelerometerAvailable)
    {
        [motionManager
            startAccelerometerUpdatesToQueue:
            [NSOperationQueue currentQueue]
            withHandler:^(CMAccelerometerData *data, NSError *error)
            {
                // Extract the acceleration components
                float xx = -data.acceleration.x;
                float yy = data.acceleration.y;
                mostRecentAngle = atan2(yy, xx);

                // Has the direction changed?
                float accelDirX = SIGN(xVelocity) * -1.0f;
                float newDirX = SIGN(xx);
                float accelDirY = SIGN(yVelocity) * -1.0f;
                float newDirY = SIGN(yy);

                // Accelerate. To increase viscosity,
                // lower the additive value
                if (accelDirX != newDirX)
                {
                    xAccel = (abs(xAccel) + 0.85f) * SIGN(xAccel);
                }
                if (accelDirY != newDirY)
                {
                    yAccel = (abs(yAccel) + 0.85f) * SIGN(yAccel);
                }

                // Apply acceleration changes to the current velocity
                xVelocity = -xAccel * xx;
                yVelocity = -yAccel * yy;
            }];
    }

    // Start the physics timer
    timer = [NSTimer scheduledTimerWithTimeInterval:0.03f
                                          target:self
                                        selector:@selector(tick)
                                        userInfo:nil
                                         repeat:YES];
}
```

```
- (void)initButterfly
{
    CGSize size;

    // Load the animation cells
    NSMutableArray *butterflies = [NSMutableArray array];
    for (int i = 1; i <= 17; i++)
    {
        NSString *fileName =
        [NSString stringWithFormat:@"%@_fd.png", i];
        UIImage image = [UIImage imageNamed:fileName];
        size = image.size;
        [butterflies addObject:image];
    }

    // Begin the animation
    butterfly = [[UIImageView alloc]
    initWithFrame: (CGRect){.size=size}];
    [butterfly setAnimationImages:butterflies];

    butterfly.animationDuration = 0.75f;
    [butterfly startAnimating];

    // Set the butterfly's initial speed and acceleration
    xAccel = 2.0f;
    yAccel = 2.0f;
    xVelocity = 0.0f;
    yVelocity = 0.0f;

    // Add the butterfly
    [self.view addSubview:butterfly];
}
```

```
-(void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];

    // Get our butterfly centered
    butterfly.center = RECTCENTER(self.view.bounds);
}
```

```
-(void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    [self initButterfly];
}
```

## 获取本 Recipe 的代码

要找到本 Recipe 的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 14 章对应的文件夹。

## Recipe：基于加速度计的滚动视图

几位读者要求我们在本版中包含一个倾斜滚动器 Recipe。倾斜滚动器使用设备内置的加速度计来控制围绕 UIScrollView 内容的运动。当用户调整设备时，内容会相应地“向下坠落”。这里不是将某个视图定位在屏幕上，而是让内容视图滚动到新的偏移量。

创建此界面的挑战在于确定设备静止时的轴应该在哪里。大多数人最初会建议，当设备背面平放、z 方向笔直指向空中时，显示应该稳定下来。事实证明，这其实是一个相当糟糕的设计选择。使用那个轴意味着在导航过程中屏幕实际上必须向远离观看者的方向倾斜。当设备旋转到偏离视线时，用户无法完全看到屏幕上正在发生什么，尤其是在坐姿使用设备时，以及站着从上方查看设备时某种程度上也是如此。

相反，Recipe 14-5 假设稳定位置是通过 z 轴指向大约 45 度来创建的，这是用户手持 iPhone 或 iPad 时的自然姿势。这介于屏幕朝上和屏幕朝前之间的中间位置。Recipe 14-5 中的数学计算也相应调整。从这个倾斜位置向后和向前倾斜，可以在调整过程中让屏幕保持最大可见性。

与 Recipe 14-4 相比，本 Recipe 的另一个变化是加速度常数低得多。这使得屏幕上的移动发生得更慢，让用户更容易减速并恢复导航。

## Recipe 14-5 倾斜滚动器

```
- (void)tick
{
    xOff += xVelocity;
    xOff = MIN(xOff, 1.0f);
    xOff = MAX(xOff, 0.0f);

    yOff += yVelocity;
    yOff = MIN(yOff, 1.0f);
    yOff = MAX(yOff, 0.0f);

    // update the content offset based on the current velocities
    UIScrollView *sv = (UIScrollView *) self.view;
    CGFloat xSize = sv.contentSize.width - sv.frame.size.width;
    CGFloat ySize = sv.contentSize.height - sv.frame.size.height;
    sv.contentOffset = CGPointMake(xOff * xSize, yOff * ySize);
}

- (void) viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    NSString *map = @"http://maps.weather.com/images/";
    map = [map stringByAppendingString:@"20x46.jpg"];
    NSOperationQueue *queue = [[NSOperationQueue alloc] init];
    [queue addOperationWithBlock:
    ^{
        // Load the weather data
        NSURL *weatherURL = [NSURL URLWithString:map];
        NSData *imageData = [NSData dataWithContentsOfURL:weatherURL];

        // Update the image on the main thread using the main queue
        [[NSOperationQueue mainQueue] addOperationWithBlock:^{
            UIImage *weatherImage = [UIImage imageWithData:imageData];
        }];
```
