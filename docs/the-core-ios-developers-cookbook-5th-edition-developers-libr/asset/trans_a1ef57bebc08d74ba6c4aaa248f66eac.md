

## 委托方法

搜索感知并不局限于数据源。在委托方法中，确定用户点击的上下文对于提供正确的响应至关重要。与前面的数据源方法类似，此委托方法通过检查回调的 table view 参数来确定哪个 table view 处于活动状态。根据选定的表格和索引，它会选择一种颜色，用于为搜索栏和导航栏着色：

```objectivec
// Respond to user selections by updating bar tint colors
- (void)tableView:(UITableView *)aTableView
    didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    UIColor *color = nil;
    if (aTableView == self.tableView)
        color = [crayons colorAtIndexPath:indexPath];
    else
    {
        if (indexPath.row < crayons.filteredArray.count)
        {
            NSString *colorName =
                crayons.filteredArray[indexPath.row];
            if (colorName)
                color = [crayons colorNamed:colorName];
        }
    }
    self.navigationController.navigationBar.barTintColor = color;
    searchBar.barTintColor = color;
}
```

## 使用搜索感知索引

食谱 9-5 强调了一些将分节表格适应搜索就绪表格的其他方法。当你支持搜索时，添加到表格索引中的第一个项目应该是 `UITableViewIndexSearch` 常量。此选项旨在仅用于表格索引中，并且仅作为索引中的第一个项目，它添加了小放大镜图标，表明该表格支持搜索。使用它来快速跳转到列表的开头。更新 tableView:sectionForSectionIndexTitle:atIndex: 以捕获用户请求。本食谱中使用的 scrollRectToVisible:animated: 调用在用户点击放大镜时手动将搜索栏移动到指定位置。否则，用户必须从第 0 节（与字母 A 关联的节）滚动回来。

在 viewWillAppear: 中添加调用，以在视图首次加载时将搜索栏滚动到屏幕外。这允许你的表格以隐藏栏的状态开始，准备在用户需要时向上滚动或跳转过去。

最后，通过主动清除搜索栏中的搜索文本来响应已取消的搜索。

## 食谱 9-5 使用搜索功能

```objectivec
// Add Search to the index
- (NSArray *)sectionIndexTitlesForTableView:
    (UITableView *)aTableView
{
    if (aTableView == searchController.searchResultsTableView)
        return nil;

    // Initialize with the search magnifying glass
    NSMutableArray *indices = [NSMutableArray
        arrayWithObject:UITableViewIndexSearch];

    for (int i = 0; i < crayons.numberOfSections; i++)
    {
        NSString *name = [crayons nameForSection:i];
        if (name) [indices addObject:name];
    }

    return indices;
}

// Handle both the search index item and normal sections
- (NSIndexPath *)tableView:(UITableView *)tableView
    sectionForSectionIndexTitle:(NSString *)title
    atIndex:(NSInteger)index
{
    if (title == UITableViewIndexSearch)
    {
        [self.tableView scrollRectToVisible:searchBar.frame
            animated:NO];
        return -1;
    }

    return [ALPHA rangeOfString:title].location;
}
```

```objectivec
// Handle the Cancel button by resetting the search text
- (void)searchBarCancelButtonClicked:(UISearchBar *)aSearchBar
{
    [searchBar setText:@""];
}

// Titles only for the main table
- (NSString *)tableView:(UITableView *)aTableView
    titleForHeaderInSection:(NSInteger)section
{
    if (aTableView == searchController.searchResultsTableView)
        return nil;

    return [crayons nameForSection:section];
}

// Upon appearing, scroll away the search bar
- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];

    NSIndexPath *path =
        [NSIndexPath indexPathForRow:0 inSection:0];
    [self.tableView scrollToRowAtIndexPath:path
        atScrollPosition:UITableViewScrollPositionTop
        animated:NO];
}
```

### 获取本食谱的代码

要找到本食谱的完整示例项目，请在浏览器中访问 [https://github.com/erica/iOS-7-Cookbook](https://github.com/erica/iOS-7-Cookbook) 并前往第 9 章的文件夹。

## 食谱：为表格添加下拉刷新

下拉刷新是一个 widely used 应用功能，在过去几年中在 App Store 中变得非常流行。它允许你通过向下拉动表格顶部足够的距离来指示请求，从而刷新表格。它的使用如此直观，以至于许多人疑惑为什么 Apple 没有将其添加到其 UITableViewController 类中。不过，在 iOS 6 中，Apple 创建了一个高度风格化且带有拉伸动画的刷新控件。在 iOS 7 中，该拉伸控件被一个更传统的活动指示器所取代，该指示器具有稍微扩展的动画，以提供控件状态的反馈（见图 9-8）。

新的 UIRefreshControl 类提供了一个极其便捷的控件，用于启动 table view 的刷新。食谱 9-6 演示了如何将其添加到你的应用程序中。创建一个新实例并将其赋值给 table view controller 的 refreshControl 属性。该控件直接显示在 table view 中，无需进一步工作。当用户向下拉动 table view 时，下拉控件将被显示并触发。

要通过程序方式激活刷新控件，使用 beginRefreshing 启动刷新事件。刷新控件会变成一个动画进度轮。当新数据准备就绪时，结束刷新（endRefreshing）并重新加载 table view。

作为 UIControl 的子类，其实例在激活时使用 target-action 向客户端发送自定义选择器。由于某种原因，它通过值改变事件进行更新。毫无疑问，Apple 早已该为像这样无状态控件触发器引入 UIControlEventTriggered 事件了。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_415_0.png)

图 9-8 你可以轻松地为表格添加下拉刷新选项。用户向下拉动以请求更新数据。

使用下拉刷新功能允许你的应用程序延迟执行昂贵例程。例如，你可以推迟从 Internet 获取新信息或计算新表格元素，直到用户触发这些操作的请求。下拉刷新将刷新操作的控制权交给你的用户，并在即时信息与计算开销之间提供了很好的平衡。

