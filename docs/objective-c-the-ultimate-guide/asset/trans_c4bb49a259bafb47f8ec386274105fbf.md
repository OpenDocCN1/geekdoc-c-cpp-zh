

```objective-c
- (void)applicationWillTerminate:(UIApplication *)application {
// Called when application is about to terminate. Save data if appropriate. See also applicationDidEnterBackground:
}

@end
```

## 构建视图控制器类声明

在视图控制器类中包含 Brightcove SDK。

将 Brightcove Player SDK 头文件导入程序中。对于 Brightcove Player SDK，添加以下导入语句：

```
@import BrightcovePlayerSDK;
```

## 查看代码

视图控制器头文件现已完成。以下是完整代码：

```
// ViewController.h
// Simple VideoPlayback

#import <UIKit/UIKit.h>

@import BrightcovePlayerSDK;

@interface ViewController : UIViewController

@end
```

## 在 Objective-C 中构建视图控制器实现

在 Objective-C 中，要从 Brightcove 目录服务播放视频，请更新视图控制器实现。

## 自定义项目以反映我们的价值观

要访问我们的 Video Cloud 账户，请输入令牌和播放列表 ID 值。

此示例显示使用 Brightcove Playback API 返回的视频，这是从我们的 Video Cloud 库中检索材料的最新且推荐的 API。

在 #import 指令下方添加我们的值：

- 此行指定我们的 Brightcove Playback API 策略密钥。
- 此处定义我们的 Video Cloud 账户 ID。
- 指定 Video Cloud 视频 ID。

```
// ** Customize these values with our own account
information **
static NSString * const kViewControllerPlaybackServicePolicyKey = @"our policy key";
static NSString * const kViewControllerAccountID = @"our account id";
static NSString * const kViewControllerVideoID = @"our video id";
```

## 声明属性

将以下类声明添加到 ViewController 接口部分：

- 向 UI 添加 Brightcove 委托。这使我们的 App 能够响应视频播放事件。
- BCOVPlaybackService 类定义用于异步从 Playback API 获取数据的方法。
- BCOVPlaybackController 类定义用于控制播放功能的方法。
- 定义 Brightcove UI 控制器的播放器视图。
- 此属性定义视频容器视图。

```
@interface ViewController ()
<BCOVPlaybackControllerDelegate>

@property (nonatomic, strong) BCOVPlaybackService *playbackService;
@property (nonatomic, strong) id<BCOVPlaybackController> playbackController;
@property (nonatomic) BCOVUIPlayerView *playerView;
@property (nonatomic, weak) IBOutlet UIView *videoContainer;

@end
```

## 定义初始化方法

在 ViewController 实现部分，编写一个调用下一步中定义的 setup 方法的 init 函数。

```
@implementation ViewController
#pragma mark the Setup Methods
- (instancetype)initWithCoder:(NSCoder *)coder
{
    self = [super initWithCoder:coder];
    if (self)
    {
        [self setup];
    }
    return self;
}
```

## 设置播放器

- 在 init 函数下方创建一个 setup 函数，当 App 加载时调用。
- 使用共享管理器创建播放控制器。Objective-C 中的 BCOVPlayerSDKManager 类是一个单例，允许我们构建其他 SDK 相关对象。
- 可选：如果我们重写 BCOVViewController 类或不使用 Brightcove 播放器和播放服务或目录，则必须将我们的 Video Cloud 账户 ID 传输到 Video Cloud Analytics。现在可以在 Video Cloud Analytics 中访问此 App 的数据。

```
- (void)setup
{
    _playbackController = [BCOVPlayerSDKManager.sharedManager createPlaybackController];
    _playbackController.analytics.account = kViewControllerAccountID; // this is Optional
    _playbackController.delegate = self;
    _playbackController.autoAdvance = YES;
    _playbackController.autoPlay = YES;

    _playbackService = [[BCOVPlaybackService alloc] initWithAccountID:kViewControllerAccountID policyKey:kViewControllerPlaybackServicePolicyKey];
}
```

## 配置播放器

在 viewDidLoad 函数中执行以下操作：

- 使用常规 VOD 结构，创建并配置 Brightcove 播放器控件。
- 将播放器视图作为子视图添加到主视图中。
- 关闭自动调整大小掩码。
- 要为播放器视图建立动态约束，请使用 Auto Layout。
- 将播放器视图分配给关联的全局变量。
- 将播放器视图链接到播放控制器。
- 此方法调用 requestContentFromPlaybackService 函数，我们将在下一步中编写该函数。

```
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading view, typically from nib.

    // Setup our player view. Create with a standard VOD layout in Objective-C.
    BCOVUIPlayerView *playerView = [[BCOVUIPlayerView alloc]
    initWithPlaybackController:self.playbackController
    options:nil controlsView:[BCOVPUIBasicControlView basicControlViewWithVODLayout] ];

    [_videoContainer addSubview:playerView];
    playerView.translatesAutoresizingMaskIntoConstraints = NO;

    [NSLayoutConstraint activateConstraints:@[
        [playerView.topAnchor constraintEqualToAnchor:_videoContainer.topAnchor],
        [playerView.rightAnchor constraintEqualToAnchor:_videoContainer.rightAnchor],
        [playerView.leftAnchor constraintEqualToAnchor:_videoContainer.leftAnchor],
        [playerView.bottomAnchor constraintEqualToAnchor:_videoContainer.bottomAnchor],
    ]];
    _playerView = playerView;

    // Associate playerView with playback controller.
    _playerView.playbackController = _playbackController;

    [self requestContentFromPlaybackService];
}
```

## 使用 Brightcove 库请求材料

要播放视频内容，必须先从我们的 Video Cloud 集合中请求视频。

在 viewDidLoad 函数下方创建一个名为 requestContentFromPlaybackService 的方法，如下所示：

```
- (void)requestContentFromPlaybackService
{
    [self.playbackService findVideoWithVideoID:kViewControllerVideoID parameters:nil completion:^(BCOVVideo *video, NSDictionary *jsonResponse, NSError *error) {
        if (video)
        {
            [self.playbackController setVideos:@[ video ]];
        }
        else
        {
            NSLog(@"ViewController Debug - The Error retrieving video: '%@'", error);
        }
    }];
}
```

## 查看代码

视图控制器的实现现已完成。以下是完整代码：

```
// ViewController.m
// Simple-Video-Playback

#import "ViewController.h"

// ** Customize these values with our own account
// information **
static NSString * const kViewControllerPlaybackServicePolicyKey = @"our policy key";
static NSString * const kViewControllerAccountID = @"our account id";
static NSString * const kViewControllerVideoID = @"our video id";

@interface ViewController ()
<BCOVPlaybackControllerDelegate>

@property (nonatomic, strong) BCOVPlaybackService *playbackService;
@property (nonatomic, strong) id<BCOVPlaybackController> playbackController;
@property (nonatomic) BCOVUIPlayerView *playerView;
@property (nonatomic, weak) IBOutlet UIView *videoContainer;

@end

@implementation ViewController

#pragma mark Setup Methods

- (instancetype)initWithCoder:(NSCoder *)coder
{
    self = [super initWithCoder:coder];
    if (self)
    {
        [self setup];
    }
    return self;
}

- (void)setup
{
    _playbackController = [BCOVPlayerSDKManager.sharedManager createPlaybackController];

    _playbackController.analytics.account = kViewControllerAccountID; // this is optional

    _playbackController.delegate = self;
    _playbackController.autoAdvance = YES;
    _playbackController.autoPlay = YES;

    _playbackService = [[BCOVPlaybackService alloc] initWithAccountID:kViewControllerAccountID policyKey:kViewControllerPlaybackServicePolicyKey];
}

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading view, typically from nib.

    // Set up our player view. Create with a standard VOD layout.
    BCOVUIPlayerView *playerView = [[BCOVUIPlayerView alloc] initWithPlaybackController:self.playbackController options:nil controlsView:[BCOVPUIBasicControlView basicControlViewWithVODLayout] ];

    [_videoContainer addSubview:playerView];
    playerView.translatesAutoresizingMaskIntoConstraints = NO;
    [NSLayoutConstraint activateConstraints:@[
    [playerView.topAnchor constraintEqualToAnchor:_videoContainer.topAnchor],
    [playerView.rightAnchor constraintEqualToAnchor:_videoContainer.rightAnchor],
    [playerView.leftAnchor constraintEqualToAnchor:_videoContainer.leftAnchor],
```
