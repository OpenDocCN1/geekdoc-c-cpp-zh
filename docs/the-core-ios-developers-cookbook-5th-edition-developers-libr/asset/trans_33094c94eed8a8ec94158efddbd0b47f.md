
## 添加页面指示器控件

UIPageControl 类提供了一排圆点，用于指示多页视图中当前显示的是哪一项。SpringBoard 主屏幕底部的那些圆点就是这类控件在实际应用中的一个例子。遗憾的是，UIPageControl 类在实际使用中令人失望。它的实例操作起来很别扭，难以点按，而且通常会让用户感到厌烦。因此在使用它时，一定要添加备用的导航选项，让这个页面控件更多地充当指示器，而不是一个真正的控件。

图 2-9 展示了一个包含三页的页面控件。点按高亮色的当前页指示器左侧或右侧会触发 UIControlEventValueChanged 事件，从而启动你设置为该控件动作的任何方法。你可以通过调用 currentPage 查询控件的新值，并通过调整 numberOfPages 属性来设置可用页数。SpringBoard 将表示页面的圆点数量限制为九个，但你的应用程序可以使用更大的数字，尤其是在横屏模式下。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_119_0.png)

图 2-9 UIPageControl 类为多页展示提供了一种可交互的指示器。点按活动圆点的左侧或右侧可以让用户选择新的页面——至少理论上是这样。该页面控件难以点按，需要用户极高的精确度，而且响应性能很差。

## 示例：图片画廊查看器

示例 2-10 使用一个 UIScrollView 实例来显示多张图片，如图 2-10 所示。用户可以通过滑动手势浏览图片，页面指示器会相应地更新。同样，用户可以点按页面控件，滚动视图会将所选页面动画滚动到位。这种双向关系是通过给页面控件添加 target-action 回调、给滚动视图添加委托回调而建立的。每个回调都会更新另一个对象，从而在两者之间形成紧密的耦合。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_120_0.png)

图 2-10 在 iOS 7 中，内容至上。唯一可见的界面元素包括页面控件和 iOS 状态栏，二者都覆盖在内容之上。

使用 UIPageControl 时常见的一个错误是没有把控件做得足够宽，以便在圆点左右两侧创建用户导航点按区域。页面控件的内在尺寸与可见尺寸非常接近，这严重限制了这些点按区域。如果只把控件居中而不扩展其宽度，就会得到一个在导航中非常难以使用的页面控件。除非这种交互会与其他触摸元素冲突，否则应通过 Auto Layout 约束或适当设置 frame，把页面控件扩展到其父视图的宽度。

iOS 7 的设计理念以内容为首要焦点，UI 装饰则受到严格限制。画廊中的图片充分利用了全部屏幕空间，包括状态栏下方的区域。恰如其分的是，iOS 状态栏不再允许半透明或不透明样式，只允许透明，提供了两种样式，用于在浅色和深色内容上切换状态栏。通过在视图控制器上返回一个 UIStatusBarStyle 的 preferredStatusBarStyle 方法中改变状态栏样式。

状态栏样式和页面指示器的着色可以修改，以便更好地适配底层的图片，可以依据图片的平均颜色或类似的度量标准。这种进阶处理就留给你作为练习。

### 注意

UIScrollView 的实现给使用 Auto Layout 排布 UI 元素带来了独特的挑战。Apple 提供了技术说明 TN2154（http://developer.apple.com/library/ios/#technotes/tn2154/_index.html），其中描述了两种方法。示例 2-10 使用的是混合方法。Auto Layout 将在第 5 章“视图约束”中更详细地讨论。

## 示例 2-10 图片画廊查看器

```
@implementation TestBedViewController

{
    PagedImageScrollView *scrollView;
    UIPageControl *pageControl;
}

- (UIStatusBarStyle)preferredStatusBarStyle
{
    return UIStatusBarStyleLightContent;
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor blackColor];
    self.navigationController.navigationBarHidden = YES;

    scrollView = [[PagedImageScrollView alloc] init];
    scrollView.delegate = self;
    [self.view addSubview:scrollView];
    PREPCONSTRAINTS(scrollView);
    ALIGN_VIEW_LEFT(self.view, scrollView);
    ALIGN_VIEW_RIGHT(self.view, scrollView);
    ALIGN_VIEW_TOP(self.view, scrollView);
    ALIGN_VIEW_BOTTOM(self.view, scrollView);
    scrollView.images = @[[UIImage imageNamed:@"bird"],
                           [UIImage imageNamed:@"ladybug"],
                           [UIImage imageNamed:@"flowers"],
                           [UIImage imageNamed:@"sheep"]];

    pageControl = [[UIPageControl alloc] init];
    pageControl.numberOfPages = scrollView.images.count;
    pageControl.currentPage = 0;
    pageControl.pageIndicatorTintColor = [UIColor grayColor];
    pageControl.currentPageIndicatorTintColor =
    [UIColor redColor];
    [pageControl addTarget:self
                      action:@selector(handlePageControlChange:)
            forControlEvents:UIControlEventValueChanged];
    [self.view addSubview:pageControl];
    PREPCONSTRAINTS(pageControl);
    ALIGN_VIEW_LEFT(self.view, pageControl);
    ALIGN_VIEW_RIGHT(self.view, pageControl);
    ALIGN_VIEW_BOTTOM_CONSTANT(self.view, pageControl, -20);
}

// Update the scrollView after page control interaction
// -(void)handlePageControlChange:(UIPageControl *)sender
{
    CGFloat offset =
    scrollView.frame.size.width * pageControl.currentPage;
    [scrollView setContentOffset:CGPointMake(offset, 0)
                     animated:YES];
}

// Update the page control after scrolling
// -(void)scrollViewDidEndDecelerating:(id)sender
{
    CGFloat distance = scrollView.contentOffset.x /
    scrollView.contentSize.width;
    NSInteger page = distance * pageControl.numberOfPages;
    pageControl.currentPage = page;
}

@end
```

## 获取本示例的代码

要找到本示例的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 2 章对应的文件夹。

## 构建工具栏

如果你为自己准备了一些便捷宏定义，那么在代码中定义和布局工具栏就很容易。下面的宏为四种可用样式的项目返回正确的 bar button item，如果你在代码中需要更多的控制选项，也可以轻松地对它们进行改造。这些宏是为自动引用计数（ARC）而设计的。如果你使用手动保留释放（MRR）开发，请务必用适当的 autorelease 调用来改造它们：

```
#define BARBUTTON(TITLE, SELECTOR) [[UIBarButtonItem alloc] \
initWithTitle:TITLE style:UIBarButtonItemStylePlain \
target:self action:SELECTOR]
#define IMAGEBUTTON(IMAGE, SELECTOR) [[UIBarButtonItem alloc] \
initWithImage:IMAGE style:UIBarButtonItemStylePlain \
target:self action:SELECTOR]
#define SYSTEMSYSTEMBUTTON(ITEM, SELECTOR) [[UIBarButtonItem alloc] \
initWithBarButtonSystemItem:ITEM \
target:self action:SELECTOR]
#define CUSTOMBARBUTTON(VIEW) [[UIBarButtonItem alloc] \
initWithCustomView:VIEW]
```

这些样式分别是文本项、图像项、系统项和自定义视图项。每个宏都提供了一个可以放入 UIToolbar 的 UIBarButtonItem。清单 2-2 演示了这些宏的实际用法，展示了如何添加每种样式，包括间隔符。你甚至可以向工具栏添加自定义视图，就像清单 2-2 所做的那样。它把一个 UISwitch 实例作为其中一个 bar button item 插入，如图 2-11 所示。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_123_0.png)

图 2-11 自定义工具栏项可以包含诸如这个开关之类的视图。

固定间隔的 bar button item 是唯一一个你需要超越这些便捷宏的情形。你必须设置该项的 width 属性来定义该项占据多少空间。这里有几点最后的提示：

-   固定间隔可以具有宽度。在所有 UIBarButtonItems 中，只有 UIBarButtonSystemItemFixedSpace 项可以被赋予宽度。因此，先创建间隔符项，设置其宽度，然后再把它添加到你的 items 数组中。
