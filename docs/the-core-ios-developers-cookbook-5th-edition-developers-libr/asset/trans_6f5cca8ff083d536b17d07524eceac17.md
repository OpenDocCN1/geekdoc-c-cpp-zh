
配方 4-1 中显示的代码用于创建清单 4-1 中显示的树。你可以使用此方法复制清单 4-1 的结果，也可以将其复制到其他应用中以查看它们的层级结构。

> 注意
>
> UIView 包含一个“秘密”方法——recursiveDescription——由 UIView 上的 UIDebugging 类别提供。该方法记录在 Apple 技术说明 https://developer.apple.com/library/ios/technotes/tn2239/_index.html 中，它会递归遍历子视图，追加每个视图的描述，并提供与配方 4-1 类似但可配置性和可读性较差的输出。作为私有方法，它只能从调试器中轻松访问。在你的代码中使用取巧手段访问此方法很可能导致你的应用被 App Store 拒绝，因此强烈不建议这样做。配方 4-1 提供了一种更简洁、更灵活的选项，没有这种重大限制。

## 配方 4-1 提取视图层级树

```
// Recursively travel down the view tree, increasing the
// indentation level for children
- (void)dumpView:(UIView *)aView atIndent:(int)indent
into:(NSMutableString *)outString
{
    // Add the indentation dashes
    for (int i = 0; i < indent; i++)
    [outString appendString:@"-"];

    // Follow that with the class description
    [outString appendFormat:@"%@ [%d] %@\n", indent,
    [aView class] description];

    // Recurse through each subview
    for (UIView *view in aView.subviews)
    [self dumpView:view atIndent:indent + 1 into:outString];
}

// Start the tree recursion at level 0 with the root view
- (NSString *)displayView:(UIView *)aView
{
    NSMutableString *outString = [NSMutableString string];
    [self dumpView:aView atIndent:0 into:outString];
    return outString;
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 4 章的文件夹。

## 探索 XIB 和 Storyboard 视图

许多 Xcode 用户在 Interface Builder（IB）中使用 storyboard 和 XIB 文件创建视图和视图控制器，而不是直接在代码中构建它们。以下代码片段演示了如何使用配方 4-1 来解构从这些资源加载的视图：

```
UIView *sampleView = [[[NSBundle mainBundle]
loadNibNamed:@"Sample" owner:self options:NULL] objectAtIndex:0];
if (sampleView) {
    NSMutableString *outstring = [NSMutableString string];
    [self dumpView:sampleView atIndent:0 into:outstring];
    NSLog(@"Dumping sample view: %@", outstring);
}
```

```
UIStoryboard *storyboard = [UIStoryboard
storyboardWithName:@"Sample" bundle:[NSBundle mainBundle]];
UIViewController *vc = [storyboard instantiateInitialViewController];
if (vc.view) {
    NSMutableString *outstring = [NSMutableString string];
    [self dumpView:vc.view atIndent:0 into:outstring];
    NSLog(@"Dumping sample storyboard: %@", outstring);
}
```

配方 4-1 的示例代码包含示例 XIB 和 storyboard 文件。你可以自行编辑它们，并通过转储代码来测试视图，以查看底层结构如何与你在 IB 中创建的呈现相匹配。

## 配方：查询子视图

视图存储其子视图的数组。通过 subviews 属性检索该数组。子视图总是在父视图之后绘制，按照它们在 subviews 数组中出现的顺序绘制。这些视图按从后到前的顺序绘制，subviews 数组反映了该绘制模式。数组中靠后出现的视图会在靠前的视图之后绘制。

subviews 属性仅返回给定视图的直接子视图。有时，你可能希望检索更完整的子视图列表，包括子视图的子视图。配方 4-2 介绍了 allSubviews()，这是一个简单的递归函数，可返回任意视图的完整子视图列表。使用视图的窗口（通过 view.window）调用此函数，可返回承载该视图的 UIWindow 中出现的完整视图集合。当你想要搜索特定视图（例如特定的滑块或按钮）时，此列表非常有用。

尽管并不常见，iOS 应用可能包含多个窗口，每个窗口都可以包含许多视图，其中一些可能显示在外部屏幕上。通过遍历每个可用窗口，可以恢复所有应用视图的完整列表。配方 4-2 中的 allApplicationViews() 函数正是这样做的。调用 [[UIApplication sharedApplication] windows] 会返回应用窗口数组。该函数会遍历这些窗口，并将它们的子视图添加到集合中。

除了知道自己的子视图外，每个视图还知道它所属的窗口。视图的 window 属性指向拥有它的窗口。配方 4-2 还包含一个名为 pathToView() 的简单函数，它返回一个父视图数组，从窗口一直到相关视图。它通过重复调用 superview 直到到达窗口实例来实现这一点。

视图还可以通过另一种方式检查其父视图祖先关系。UIView 上的 isDescendantOfView: 方法用于确定一个视图是否位于另一个视图内，即使该视图不是它的直接父视图。此方法返回一个简单的布尔值。YES 表示该视图派生自作为参数传递给该方法的视图。

## 配方 4-2 子视图实用函数

```
// Return an exhaustive descent of the view's subviews
NSArray *allSubviews(UIView *aView)
{
    NSArray *results = aView.subviews;
    for (UIView *eachView in aView.subviews)
    {
        NSArray *subviews = allSubviews(eachView);
        if (subviews)
            [results arrayByAddingObjectsFromArray:subviews];
    }
    return results;
}
```

```
// Return all views throughout the application
NSArray *allApplicationViews()
{
    NSArray *results = [[UIApplication sharedApplication] windows];
    for (UIWindow *window in
        [UIApplication sharedApplication].windows)
    {
        NSArray *subviews = allSubviews(window);
        if (subviews)
            [results arrayByAddingObjectsFromArray:subviews];
    }
    return results;
}
```

```
// Return an array of parent views from the window down to the view
NSArray *pathToView(UIView *aView)
{
    NSMutableArray *array = [NSMutableArray arrayWithObject:aView];
    UIView *view = aView;
    UIView *window = aView.window;
    while (view != window)
    {
        view = [view superview];
        [array insertObject:view atIndex:0];
    }
    return array;
}
```

### 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 4 章的文件夹。

## 管理子视图

UIView 类提供了许多用于构建和管理视图的方法。这些方法让你可以添加、排序、移除和查询视图层级。如图 4-1 所示，此层级控制视图的顺序。更新视图彼此关联的方式会改变用户在应用中看到的布局。以下是处理典型视图管理任务的一些方法。

### 添加子视图

在父视图上调用 addSubview: 可添加新的子视图。此方法会在父视图中最前面添加一个子视图，置于任何现有视图之上。若要将子视图插入到视图层级中除最前面之外的特定位置，SDK 提供了三个实用方法：

- insertSubview:atIndex:
- insertSubview:aboveSubview:
- insertSubview:belowSubview:

这些方法控制视图插入发生的位置。插入可以相对于另一个视图，也可以移动到 subviews 数组的特定索引处。above 和 below 方法分别将子视图添加到给定子视图的前面或后面。插入会增加任何后续视图的索引，并且不会替换任何现有视图。

### 重新排序和移除子视图

当用户与屏幕交互时，应用通常会重新排序和移除视图。iOS SDK 提供了几种简单的方法来完成此操作，让你可以更改视图的顺序和内容：

- 使用 [parentView exchangeSubviewAtIndex:i withSubviewAtIndex:j] 交换两个视图的位置。
