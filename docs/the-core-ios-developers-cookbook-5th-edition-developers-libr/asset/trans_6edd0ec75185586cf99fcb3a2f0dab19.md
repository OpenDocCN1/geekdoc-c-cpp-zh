
书籍控制器创建便捷方法还接受第二个参数：样式。示例 7-6 允许开发者构建四种书籍样式：传统书籍、纵向书籍以及两种滚动样式：

```
typedef enum {
    BookLayoutStyleBook, // side by side in landscape
    BookLayoutStyleFlipBook, // side by side in portrait
    BookLayoutStyleHorizontalScroll,
    BookLayoutStyleVerticalScroll,
} BookLayoutStyle;
```

标准书籍在纵向模式下显示一页（书脊垂直位于左侧），在横向模式下并排显示（书脊垂直位于中间）。这对应于标准西式书籍，翻页方向从左到右。

“翻转”式书籍使用水平书脊。在横向模式下，书脊位于顶部，一次显示一页。在纵向模式下，则扩展为两页，水平书脊位于中间，处于顶部和底部之间的一半位置。

两种滚动布局允许你水平滚动和垂直滚动浏览单页。你不能将多页（并排）布局与滚动一起使用。

viewWillDisappear 中的拆除过程允许书籍控制器退出其监管：

```
- (void)viewWillDisappear:(BOOL)animated
{
    [super viewWillDisappear:animated];
    [bookController willMoveToParentViewController:nil];
    [bookController.view removeFromSuperview];
    [bookController removeFromParentViewController];
}
```

## 探索该示例

示例 7-6 通过为每个视图控制器的视图标记页码来处理其委托和数据源职责。它使用此数字来准确知道任何时刻呈现的是哪一页，并将按索引生成视图控制器的任务委托给另一个类 BookDelegate。

页面控制器本身在其视图控制器数组中始终存储零页、一页或两页。零页意味着控制器尚未正确设置。一页用于屏幕边缘的书脊位置，两页用于中央书脊。如果页数与书脊设置不完全匹配，你将遇到相当糟糕的运行时崩溃。

这些页面中呈现的控制器由两个数据源方法生成，它们实现前后回调。在页面控制器的原生实现中，控制器严格由它们彼此之间的关系定义，而不是由索引定义。此示例用一个简单的数字替换了这些关系，并向其委托请求给定索引处的页面。

在这里，给定方向，useSideBySide: 方法确定书脊放置的位置，从而确定同时显示多少个控制器。此实现将横向设置为并排，将纵向设置为单页。你可能希望为你的应用程序更改此设置。例如，你可能会在 iPhone 上只使用一页，无论方向如何，以增强文本可读性。

示例 7-6 允许基于用户和基于应用程序的页面控制。用户可以滑动和轻拍到新页面，或者应用程序可以发送 moveToPage: 请求。这允许你在页面视图控制器的手势识别器之外添加外部控件。

页面翻转的方向通过比较新页码与旧页码来设置。此示例使用西式翻页，其中较大的数字位于右侧，页面向左翻转。你可能需要根据中东和亚洲国家的情况进行调整。

示例 7-6 持续将当前页存储到系统默认设置中，以便在应用程序重新启动时可以恢复。当用户翻到给定页面时，它还会通知其委托。

## 构建演示索引

页面视图控制器的滚动布局允许你添加可选索引（利用页面控件）。任何使用滚动布局样式（UIPageViewControllerTransitionStyleScroll）的书籍都可以实现两个数据源方法。iOS 使用它们来构建你在图 7-5（右侧）中看到的滚动书籍底部的指示器。

正如你从此代码片段中所见，自其诞生以来，该实现就有点不稳定：

```
-(NSInteger)presentationIndexForPageViewController:
    (UIPageViewController *)pageViewController
{
    // Silently borked in iOS 6 & 7
    // return (self currentPage);
    return 0;
}
```

```
-(NSInteger)presentationCountForPageViewController:
    (UIPageViewController *)pageViewController
{
    if (bookDelegate &&
        [bookDelegate respondsToSelector:@selector(numberOfPages)])
        return [bookDelegate numberOfPages];
    return 0;
}
```

Apple 的文档指出，`presentationIndexForPageViewController` 应返回所选项目的索引。不幸的是，这会导致混乱（以及崩溃）。从演示索引返回 `0`，并将页数用于演示计数，会产生最稳定的指示器。这里使用的页数通过名为 `numberOfPages` 的可选方法委托给书籍的委托。

请注意，你的索引与页数和当前页码之间并不限于一对一关联。对于一本大书，你可以想象将这个数字适当缩小，使每个页面点对应 5 页或 10 页，显示阅读进度而无需精确的页码对应。

> **注意**
> 
> Apple 允许你访问页面视图控制器的手势识别器，以根据触摸在页面上的位置允许或禁止基于触摸的翻页。不要这样做。首先，这种方法对基于滚动的控制器无效。其次，添加识别器委托方法往往会破坏应用程序的稳定性。

## 示例 7-6 创建页面视图控制器包装器

```
// Define a custom delegate protocol for this wrapper class
@protocol BookControllerDelegate <NSObject>:
- (id)viewControllerForPage:(NSInteger)pageNumber;
@optional
- (NSInteger)numberOfPages; // for scrolling layouts
- (void)bookControllerDidTurnToPage:(NSInteger *)pageNumber;
@end

// A book controller wraps the page view controller
@interface BookController : UIPageViewController
<UIPageViewControllerDelegate, UIPageViewControllerDataSource>
+ (instancetype)bookControllerWithDelegate,
(id<BookControllerDelegate>)theDelegate
style:(UIPageViewControllerStyle)style;
- (void)moveToPage:(NSInteger)requestedPage;
- (int)currentPage;

@property (nonatomic, weak)
    id <BookControllerDelegate> bookDelegate;
@property (nonatomic, assign) NSInteger pageNumber;
@property (nonatomic) UIPageViewControllerStyle layoutStyle;
@end

#pragma mark - Book Controller
@implementation BookController
```

```
#pragma mark Utility
// Page controllers are numbered using tag
// (NSInteger)currentPage
{
    NSInteger pageCheck = ((UIViewController *)[self.viewControllers objectAtIndex:0]).view.tag;
    return pageCheck;
}
```

```
#pragma mark Presentation indices for page indicator (Data Source)
// (NSInteger)presentationIndexForPageViewController:
// (UIViewController *)pageViewController
{
    // Slightly borked in iOS 6 & 7
    // return [self currentPage];
    return 0;
}
```

```
- (NSInteger)presentationCountForPageViewController:
(UIViewController *)pageViewController
{
    if (_bookDelegate && [_bookDelegate respondsToSelector:@selector(numberOfPages)])
        return [_bookDelegate numberOfPages];
}
return 0;
}
```

```
#pragma mark Page Handling
// Update if you'd rather use some other decision strategy
// (BOOL)useSideBySide: (UIInterfaceOrientation)orientation
{
    BOOL isLandscape =
    UIInterfaceOrientationIsLandscape(orientation);
}
// Each layout style determines whether side by side is used
switch (_layoutStyle)
{
    case BookLayoutStyleHorizontalScroll:
    case BookLayoutStyleVerticalScroll: return NO;
    case BookLayoutStyleFlipBook: return isLandscape;
    default: return isLandscape;
}
}
```

```
// Update the current page, set defaults, call the delegate
- (void)updatePageTo:(NSInteger)newPageNumber
{
    _pageNumber = newPageNumber;

    ([NSUserDefaults standardUserDefaults]
     setInteger:_pageNumber forKey:DEFAULTS_BOOKPAGE);
    [[NSUserDefaults standardUserDefaults] synchronize];

    SAFE_PERFORM_WITH_ARG(bookDelegate,
                          @selector(bookControllerDidTurnToPage:),
                          @[_pageNumber]);
}

// Request view controller from delegate
- (UIViewController *)controllerAtPage:(NSInteger)aPageNumber
{
    if ([bookDelegate respondsToSelector:@selector(viewControllerForPage:)])
    {
        UIViewController *controller =
        [bookDelegate viewControllerForPage:aPageNumber];
        controller.view.tag = aPageNumber;
        return controller;
    }
    return nil;
}

// Update interface to the given page
// (void)fetchControllersForPage:(NSInteger)requestedPage
// orientation:(UIInterfaceOrientation)orientation
{
    BOOL sideBySide = [self useSideBySide:orientation];
    NSInteger numberOfPagesNeeded = sideBySide ? 2 : 1;
    NSInteger currentCount = self.viewControllers.count;

    NSInteger leftPage = requestedPage;
    if (sideBySide && (leftPage % 2))
        leftPage = floor(leftPage / 2) * 2;

    // Only check against current page when count is appropriate
    if (currentCount == numberOfPagesNeeded)
    {
        if (_pageNumber == requestedPage) return;
        if (_pageNumber == leftPage) return;
    }

    // Decide the prevailing direction, check new page against the old
    UIPageViewControllerNavigationDirection direction =
}
```
