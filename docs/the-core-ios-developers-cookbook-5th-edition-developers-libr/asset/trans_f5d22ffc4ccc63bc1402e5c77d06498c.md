

配方 9-6 中提到的 DataManager 类使用操作队列异步加载其数据：

```objective-c
-(void)loadData
{
    NSString *rss = @"http://itunes.apple.com/us/rss/topalbums/limit=30/xml";
    NSOperationQueue *queue = [[NSOperationQueue alloc] init];
    [queue addOperationWithBlock:^{
        root = [[XMLParser sharedInstance] parseXMLFromURL:[NSURL URLWithString:rss]];
        [[NSOperationQueue currentQueue] addOperationWithBlock:^{
            [self handleData];
        }];
    }];
}
```

这种做法确保数据加载不会阻塞主线程。刷新控件的进度轮盘不会受到阻碍，用户可以自由地与你的应用中的其他 UI 元素进行交互。获取完成后，将控制权移回主线程：

```objective-c
if (delegate && [delegate respondsToSelector:@selector(dataIsReady:)]) {
    [delegate performSelectorOnMainThread:@selector(dataIsReady:) withObject:self waitUntilDone:NO];
}
```

配方 9-6 除了刷新控件之外还提供了一个 Load（加载）按钮。大多数应用会省略这种冗余，但配方 9-6 包含它是为了展示它将如何与刷新控件交互。当用户点击 Load 时，你仍然需要执行刷新控件的 startRefreshing 和 endRefreshing 方法。这确保刷新控件与手动重新加载同步运行。

## 配方 9-6 在你的表格中构建下拉刷新

```objective-c
-(void)dataIsReady:(id)sender
{
    // Update the title
    self.title = @"iTunes Top Albums";
    // Reenable the bar button item
    self.navigationItem.rightBarButtonItem.enabled = YES;
    // Stop refresh control animation and update the table
    [self.refreshControl endRefreshing];
    [self.tableView reloadData];
}
```

```objective-c
-(void)loadData
{
    // Provide user status update
    self.title = @"Loading...";

    // Disable the bar button item
    self.navigationItem.rightBarButtonItem.enabled = NO;

    // Start refreshing
    [self.refreshControl beginRefreshing];

    [manager loadData];
}
```

```objective-c
- (void)viewDidLoad
{
    [super viewDidLoad];

    self.tableView.rowHeight = 72.0f;
    [self.tableView registerClass:[UITableViewCell class]
                 forCellReuseIdentifier:@"generic"];

    // Offer a bar button item and...
    self.navigationItem.rightBarButtonItem =
    BARBUTTON(@"Load", #selector(loadData));

    // Alternatively, use the refresh control
    self.refreshControl = [[UIRefreshControl alloc] init];
    [self.refreshControl addTarget:self action:@selector(loadData)
    forControlEvents:UIControlEventValueChanged];

    // This custom data manager asynchronously (nonblocking) loads
    // data in a secondary thread
    manager = [[DataManager alloc] init];
    manager.delegate = self;
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 9 章对应的文件夹。

## 配方：添加操作行

操作行（又称抽屉单元格）在用户点击与之关联的单元格时会滑开，以展示额外的、针对该单元格的功能。你可能在诸如 Tweetbot（http://tapbots.com）这样的商业应用中见过这类功能。配方 9-7 构建了一个操作行表格，其每个抽屉中都包含一对按钮（见图 9-9）。点击时，Title 按钮会将导航栏上的标题设置为单元格文本；Alert 按钮则会在弹出式警告框中显示相同的字符串。iOS 开发者 Bilal Sayed Ahmad（Twitter 上的 @Demonic_BLITZ）建议将本配方加入 Cookbook，这段代码的灵感来自他创建的一个示例项目。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_418_0.png)

图 9-9 操作行提供针对特定单元格的操作，当用户选中某个单元格时会滑开。在此示例中，用户点击了 Romeo 单元格，展开了一个隐藏的抽屉，其中包含 Title 和 Alert 按钮。

配方 9-7 的实现方式是在其表格视图中添加一个幻影单元格。所有其他单元格都会围绕它的存在进行调整。实现从调整报告每个分区行数的方法开始。抽屉位于 actionRowPath。当幻影单元格存在时，单元格数量增加一个。当它被隐藏时，数据源只需报告其项目的正常数量。

viewDidLoad 方法注册了两种单元格类型：一种用于标准行，一种用于操作行。当传入被识别为自定义索引的路径时，数据源会返回一个自定义单元格。

操作单元格还有其他特殊之处。它不能被选中。配方 9-7 的 tableView: willSelectRowAtIndexPath: 方法通过在传入操作行路径时返回 nil 来确保这一点。

大部分实现工作发生在 tableView:didSelectRowAtIndexPath: 方法中。它通过更改路径并执行表格更新来移动操作抽屉。这里，代码考虑了三种可能的状态：抽屉关闭且点击了一个新单元格、抽屉打开且点击了同一个单元格，以及抽屉打开且点击了不同的单元格。

每当抽屉关闭时，操作行路径始终为 nil。当点击某个单元格时，该方法会将新抽屉的路径设置为紧接在被点击单元格之后。如果用户在抽屉打开时点击其上方关联的单元格，抽屉就会“关闭”，路径被重新设置为 nil。当用户点击不同的单元格时，该方法会根据新单元格位于旧操作抽屉下方还是上方来调整其计算。

这里使用的 beginUpdates 和 endUpdates 方法对允许对表格操作进行同时动画处理。使用这一代码块可以平滑地引入由移动、添加和移除操作抽屉所产生的所有行变化。

## 配方 9-7 向表格添加操作抽屉

```objective-c
// Rows per section
- (NSInteger)tableView:(UITableView *)aTableView
numberOfRowsInSection:(NSInteger)section
{
    return items.count + (self.actionRowPath != nil);
}

// Return a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)aTableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    if ((self.actionRowPath isEqual:indexPath))
    {
        // Action Row
        CustomCell *cell = (CustomCell *)[self.tableView
dequeueReusableCellWithIdentifier:@"action"
forIndexPath:indexPath];
        [cell setActionTarget:self];
        return cell;
    }
    else
    {
        // Normal cell
        UITableViewCell *cell = [self.tableView
dequeueReusableCellWithIdentifier:@"cell"
forIndexPath:indexPath];

        // Adjust item lookup around action row if needed
        NSInteger adjustedRow = indexPath.row;
        if (_actionRowPath &&
            _actionRowPath.row < indexPath.row)
            adjustedRow--;
        cell.textLabel.text = items[adjustedRow];
        cell.textLabel.textColor = [UIColor blackColor];
        cell.selectionStyle = UITableViewCellSelectionStyleGray;
        return cell;
    }
}

- (NSIndexPath *)tableView:(UITableView *)tableView
    willSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    // Only select normal cells
    if ([indexPath isEqual:self.actionRowPath]) return nil;
    return indexPath;
}

-(void)deselect
{
    NSArray *paths = [self.tableView indexPathsForSelectedRows];
    if (![paths count]) return;
    NSIndexPath *path = paths[0];
    [self.tableView deselectRowAtIndexPath:path animated:YES];
}

-(void)tableView:(UITableView *)tableView
    didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    NSArray *pathsToAdd;
    NSArray *pathsToDelete;
    if ([self.actionRowPath.previous isEqual:indexPath])
    {
        // Hide action cell
        pathsToDelete = @[self.actionRowPath];
        self.actionRowPath = nil;
        [self deselect];
    }
    else if (self.actionRowPath)
    {
        // Move action cell
        BOOL before = [indexPath before:self.actionRowPath];
        pathsToDelete = @[self.actionRowPath];
        self.actionRowPath = before ? indexPath.next : indexPath;
        pathsToAdd = @[self.actionRowPath];
    }
    else
    {
        // New action cell
        pathsToAdd = @[indexPath.next];
        self.actionRowPath = indexPath.next;
    }

    // Animate the deletions and insertions
    [self.tableView beginUpdates];
    if (pathsToDelete.count)
    {
        [self.tableView deleteRowsAtIndexPaths:pathsToDelete
        withRowAnimation:UITableViewRowAnimationNone];
    }
    if (pathsToAdd.count)
    {
        [self.tableView insertRowsAtIndexPaths:pathsToAdd
        withRowAnimation:UITableViewRowAnimationNone];
    }
    [self.tableView endUpdates];
}

// Set up table
- (void)viewDidLoad
{
    [super viewDidLoad];
    self.tableView.rowHeight = 60.0f;
    self.tableView.backgroundColor =
    [UIColor colorWithWhite:0.75f alpha:1.0f];
    [self.tableView registerClass:[UITableViewCell class]
    forCellReuseIdentifier:@"cell"];
    [self.tableView registerClass:[CustomCell class]
    forCellReuseIdentifier:@"action"];
    items = @"Alpha Bravo Charlie Delta Echo Foxtrot Golf \
    Hotel India Juliet Kilo Lima Mike November Oscar Papa \
    Quebec Romeo Sierra Tango Uniform Victor Whiskey Xray \
    Yankee Zulu" componentsSeparatedByString:@" ";
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 9 章对应的文件夹。

