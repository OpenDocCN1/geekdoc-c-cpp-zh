

```
// Optional to set background color to clear the color
[bannerView setBackgroundColor:[UIColor clearColor]];
[self.view addSubview:bannerView];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

#pragma mark - AdViewDelegates

- (void)bannerView:(ADBannerView *)banner didFailToReceiveAdWithError:(NSError *)error {
    NSLog(@"The Error loading");
}

- (void)bannerViewDidLoadAd:(ADBannerView *)banner {
    NSLog(@"The Ad loaded");
}

- (void)bannerViewWillLoadAd:(ADBannerView *)banner {
    NSLog(@"The Ad will load");
}

- (void)bannerViewActionDidFinish:(ADBannerView *)banner {
    NSLog(@"The Ad did finish");
}
@end
```

## GameKit 在 iOS 中

GameKit 是一个为 iOS 应用程序提供排行榜、成就等更多功能的框架。在本教程中，我们将描述安装排行榜和更改分数所需的步骤。

涉及的步骤

- 步骤 1：确保在 iTunes Connect 中拥有唯一的 App ID，并在 Xcode 中使用相关的配置文件更新应用程序的包 ID 和代码签名。
- 步骤 2：创建新应用程序并编辑其详细信息。我们可以在 apple-add new applications 文档中了解更多关于此内容的信息。
- 步骤 3：在应用程序页面的“管理游戏中心”中设置排行榜，添加单个排行榜并指定排行榜 ID 和分数类型。这里我们提供排行榜 ID。
- 步骤 4：以下阶段与处理代码和为我们的应用程序开发 UI 相关。
- 步骤 5：创建单视图应用程序，并输入 iTunes Connect 中给出的标识符作为包标识符。
- 步骤 6：更新 ViewController.xib。
- 步骤 7：选择我们的项目文件，然后是目标，最后是 GameKit.framework。
- 步骤 8：为新插入的按钮创建 IBAction。
- 步骤 9：对 ViewController.h 文件进行以下更改：

```
#import <UIKit/UIKit.h>
#import <GameKit/GameKit.h>

@interface ViewController : UIViewController <GKLeaderboardViewControllerDelegate>

- (IBAction)updateScore:(id)sender;
- (IBAction)showLeaderBoard:(id)sender;

@end
```

- 步骤 10：对 ViewController.m 进行以下更改：

```
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    if ([GKLocalPlayer localPlayer].authenticated == NO) {
        [[GKLocalPlayer localPlayer] authenticateWithCompletionHandler:^(NSError *error) {
            NSLog(@"Error%@", error);
        }];
    }
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (void)updateScore:(int64_t)score forLeaderboardID:(NSString *)category {
    GKScore *scoreObj = [[GKScore alloc] initWithCategory:category];
    scoreObj.value = score;
    scoreObj.context = 0;

    [scoreObj reportScoreWithCompletionHandler:^(NSError *error) {
        // Comment code can be added here
        UIAlertView *alert = [[UIAlertView alloc] initWithTitle:nil message:@"Score Updated Successfully!"
                                                        delegate:self cancelButtonTitle:@"Ok" otherButtonTitles:nil];
        [alert show];
    }];
}

- (IBAction)updateScore:(id)sender {
    [self updateScore:200 forLeaderboardID:@"tutorialsPoint"];
}

- (IBAction)showLeaderBoard:(id)sender {
    GKLeaderboardViewController *leaderboardViewController = [[GKLeaderboardViewController alloc] init];
    leaderboardViewController.leaderboardDelegate = self;
    [self presentModalViewController:leaderboardViewController animated:YES];
}

#pragma mark - GameKit delegates

- (void)leaderboardViewControllerDidFinish:(GKLeaderboardViewController *)viewController {
    [self dismissModalViewControllerAnimated:YES];
}
@end
```

## iOS 中的故事板

iOS 5 引入了故事板。当我们使用故事板时，应将部署目标设置为 5.0 或更高版本。故事板帮助我们创建应用程序的所有屏幕，并在单个界面 MainStoryboard.storyboard 下将它们连接起来。它还有助于减少推送和显示视图控制器的代码量。

涉及的步骤

- 步骤 1：创建单视图应用程序，并在创建应用程序时确保选中了故事板复选框。
- 步骤 2：选择带有单个视图控制器的 MainStoryboard.storyboard。在添加另一个视图控制器后更新视图控制器。
- 步骤 3：现在，链接两个视图控制器。右键单击“显示模态”按钮，并将其移动到左侧视图控制器的右侧视图控制器。
- 步骤 4：从显示的三个选项中选择一个模态。
- 步骤 5：对 ViewController.h 进行以下更改：

```
#import <UIKit/UIKit.h>

@interface ViewController : UIViewController

-(IBAction)done:(UIStoryboardSegue *)segue;

@end
```

- 步骤 6：对 ViewController.m 进行以下更改：

```
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (IBAction)done:(UIStoryboardSegue *)segue {
    [self.navigationController popViewControllerAnimated:YES];
}

@end
```

- 步骤 7：选择 MainStoryboard.storyboard，右键单击右侧视图控制器上的“退出”按钮，然后选择“完成”并将其与返回按钮链接。

## iOS 中的自动布局

iOS 6.0 中添加了自动布局。使用自动布局时，我们应将部署目标设置为 6.0 或更高版本。自动布局允许我们设计兼容多种方向和设备的界面。

### 我们示例的目标

我们将添加两个按钮，位于距屏幕中心特定距离的位置。此外，我们将尝试添加一个可调整大小的文本框，位于按钮上方特定距离的位置。

### 我们的策略

我们将向代码中添加一个文本框、两个按钮及其各自的约束。每个 UI 元素的约束将被生成并应用到父视图。为了获得所需的结果，我们必须为添加的每个 UI 项目禁用自动调整大小。

### 涉及的步骤

- 步骤 1：创建基本的基于视图的应用程序。
- 步骤 2：我们将仅修改 ViewController.m，如下所示：

```
#import "ViewController.h"

@interface ViewController ()
@property (nonatomic, strong) UIButton *leftButton;
@property (nonatomic, strong) UIButton *rightButton;
@property (nonatomic, strong) UITextField *textfield;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    UIView *superview = self.view;

    /*1. Create leftButton and add to view*/
    self.leftButton = [UIButton buttonWithType:UIButtonTypeRoundedRect];
    self.leftButton.translatesAutoresizingMaskIntoConstraints = NO;
    [self.leftButton setTitle:@"LeftButton" forState:UIControlStateNormal];
    [self.view addSubview:self.leftButton];

    /* 2. Constraint to the position LeftButton's X*/
    NSLayoutConstraint *leftButtonXConstraint = [NSLayoutConstraint constraintWithItem:self.leftButton attribute:NSLayoutAttributeCenterX relatedBy:NSLayoutRelationGreaterThanOrEqual toItem:superview attribute:NSLayoutAttributeCenterX multiplier:1.0 constant:-60.0f];

    /* 3. Constraint to the position LeftButton's Y*/
    NSLayoutConstraint *leftButtonYConstraint = [NSLayoutConstraint constraintWithItem:self.leftButton attribute:NSLayoutAttributeCenterY relatedBy:NSLayoutRelationEqual toItem:superview attribute:NSLayoutAttributeCenterY multiplier:1.0f constant:0.0f];

    /* 4. Add constraints to the button's supervisor*/
    [superview addConstraints:@[leftButtonXConstraint, leftButtonYConstraint]];

    /* 5. Create the rightButton and add to our view*/
    self.rightButton = [UIButton buttonWithType:UIButtonTypeRoundedRect];
    self.rightButton.translatesAutoresizingMaskIntoConstraints = NO;
    [self.rightButton setTitle:@"RightButton" forState:UIControlStateNormal];
    [self.view addSubview:self.rightButton];

    /* 6. Constraint to the position RightButton's X*/
    NSLayoutConstraint *rightButtonXConstraint = [NSLayoutConstraint constraintWithItem:self.rightButton attribute:NSLayoutAttributeCenterX relatedBy:NSLayoutRelationGreaterThanOrEqual toItem:superview attribute:NSLayoutAttributeCenterX multiplier:1.0 constant:60.0f];

    /* 7. Constraint to the position RightButton's Y*/
    rightButtonXConstraint.priority = UILayoutPriorityDefaultHigh;
    NSLayoutConstraint *centerYMyConstraint = [NSLayoutConstraint constraintWithItem:self.rightButton attribute:NSLayoutAttributeCenterY relatedBy:NSLayoutRelationGreaterThanOrEqual toItem:superview attribute:NSLayoutAttributeCenterY multiplier:1.0f constant:0.0f];
    [superview addConstraints:@[centerYMyConstraint, rightButtonXConstraint]];
```
