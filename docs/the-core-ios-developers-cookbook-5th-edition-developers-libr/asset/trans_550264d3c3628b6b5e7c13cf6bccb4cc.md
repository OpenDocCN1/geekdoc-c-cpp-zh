

![](img/7fb1770b24e24978c260ab0c4aeba5d4_530_0.png)

图 12-2 食谱 12-1 使用最少的编程代码创建了一个功能齐全的数据表。核心数据（Core Data）驱动所有这些功能，从单元格内容到章节标题再到索引。

## 注意

在本章的食谱之间，请重置模拟器或从设备上删除 Hello World 应用程序，因为它们都使用同一个数据库文件（Person.sqlite），该文件将保留在“文稿”文件夹中。

## 食谱 12-1 使用核心数据构建分节表格

```objc
#pragma mark Data Source
// Number of sections
- (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView
{
    return dataHelper.fetchedResultsController.sections.count;
}
// Rows per section
- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    id <NSFetchedResultsSectionInfo> sectionInfo =
    dataHelper.fetchedResultsController.sections[section];
    return sectionInfo.numberOfObjects;
}
```

```objc
// Return the title for a given section
- (NSString *)tableView:(UITableView *)tableView titleForHeaderInSection:(NSInteger)section
{
    NSArray *titles = [dataHelper.fetchedResultsController sectionIndexTitles];
    if (titles.count < section)
        return @"Error";
    return titles[section];
}
```

```objc
// Section index titles
- (NSArray *)sectionIndexTitlesForTableView:(UITableView *)aTableView
{
    return [dataHelper.fetchedResultsController sectionIndexTitles];
}
```

```objc
// Populate a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    UITableViewCell *cell =
    [tableView dequeueReusableCellWithIdentifier:@"cell" forIndexPath:indexPath];
    Person *person =
    (Person *)[dataHelper.fetchedResultsController objectAtIndexPath:indexPath];
    cell.textLabel.text = person.fullname;
    return cell;
}
```

```objc
#pragma mark Delegate
- (void)didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    // When a row is selected, update title accordingly
    Person *person =
    [(Person *)[[dataHelper fetchedResultsController] objectAtIndexPath:indexPath]];
    self.title = person.fullname;
}
```

### 获取该食谱的代码

要查找此食谱的完整示例项目，请打开浏览器访问 https://github.com/erica/iOS-7-Cookbook 并进入第 12 章的文件夹。

## 食谱：搜索表格与核心数据

核心数据存储旨在与 NSPredicate 高效协作。谓词允许你创建获取请求，该请求仅选择符合谓词规则的管理对象。向获取请求中添加谓词可以将获取结果限制为匹配的对象。食谱 12-2 利用了本章前文介绍的谓词，为表格视图添加搜索功能。

用户可以搜索姓氏与其输入的搜索字符串匹配的条目。随着表格顶部搜索栏中的文本变化，搜索栏的代理会接收 searchBar:textDidChange: 回调。进而，该回调方法会执行新的获取操作，并以该字符串作为搜索基础。

只需对食谱 12-1 进行少量修改即可支持表格内的搜索，如食谱 12-2 所示：

- loadView 方法添加了一个搜索控制器；viewDidAppear: 方法将搜索框滚动到不可见的位置。
- 章节索引扩展以包含一个搜索图标，并且用于索引的方法尊重该图标，通过滚动搜索控制器框架到可见区域。
- 搜索栏代理方法在搜索框内容变化时获取新结果。它们提交一个新的核心数据获取请求，并使用这些结果来填充表格视图。

总之，这些少量修改创建了一个由搜索字段驱动的表格，可以响应用户发起的查询。正如食谱 12-1 和 12-2 所示，让表格视图与核心数据配合工作所花费的工作量出奇地少。

## 食谱 12-2 使用带有谓词的获取请求

```objc
// Section index titles plus search
- (NSArray *)sectionIndexTitlesForTableView:(UITableView *)aTableView
{
    if (aTableView == searchController.searchResultsTableView)
        return nil;
    return [[NSArray arrayWithObject:UITableViewIndexSearch] arrayByAddingObjectsFromArray:[dataHelper.fetchedResultsController sectionIndexTitles]];
}
```

```objc
// Allow scrolling to search bar
- (NSInteger)tableView:(UITableView *)tableView sectionForSectionIndexTitle:(NSString *)title atIndex:(NSInteger)index
{
    if (title == UITableViewIndexSearch)
    {
        [self.tableView scrollRectToVisible:searchController.searchBar.frame animated:NO];
        return -1;
    }
    return [dataHelper.fetchedResultsController.sectionIndexTitles indexOfObject:title];
}
```

```objc
// Return a cell specific to the table being shown
- (UITableViewCell *)tableView:(UITableView *)aTableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    [aTableView registerClass:[UITableViewCell class] forCellReuseIdentifier:@"cell"];
    UITableViewCell *cell =
    [aTableView dequeueReusableCellWithIdentifier:@"cell" forIndexPath:indexPath];
    Person *person = [dataHelper.fetchedResultsController objectAtIndexPath:indexPath];
    cell.textLabel.text = person.fullname;
    return cell;
}
```

```objc
// Handle cancel by fetching all data
- (void)searchBarCancelButtonClicked:(UISearchBar *)aSearchBar
{
    aSearchBar.text = @"";
    [dataHelper fetchData];
}
```

```objc
// Handle search field update by fetching matching entries
- (void)searchBar:(UISearchBar *)aSearchBar textDidChange:(NSString *)searchText
{
    [dataHelper fetchItemsWatching:aSearchBar.text forAttribute:@"surname" sortingBy:nil];
}
```

```objc
// Set up search and Core Data
- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.tableView = [[UITableView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    // Create a search bar
    UISearchBar *searchBar =
    [[UISearchBar alloc] initWithFrame:CGRectMake(0.0f, 0.0f, 0.0f, 44.0f)];
    searchBar.autocorrectionType = UITextAutocorrectionTypeNo;
    searchBar.autocapitalizationType = UITextAutocapitalizationTypeNone;
    searchBar.keyboardType = UIKeyboardTypeAlphabet;
    searchBar.delegate = self;
    self.tableView.tableHeaderView = searchBar;

    // Create the search display controller
    searchController = [[UISearchDisplayController alloc] initWithSearchBar:searchBar contentsController:self];
    searchController.searchResultsDataSource = self;
    searchController.searchResultsDelegate = self;

    // Establish Core Data
    dataHelper = [[CoreDataHelper alloc] init];
    dataHelper.entityName = @"Person";
    dataHelper.defaultSortAttribute = @"surname";

    // Check for existing data
    BOOL firstRun = [dataHelper hasStore];

    // Set up Core Data
    [dataHelper setupCoreData];
    if (firstRun)
    {
        [self initializeData];
    }

    [dataHelper fetchData];
    [self.tableView reloadData];
}
```

```objc
// Hide the search bar
- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    NSIndexPath *path = [NSIndexPath indexPathForRow:0 inSection:0];
    [self.tableView scrollToRowAtIndexPath:path atScrollPosition:UITableViewScrollPositionTop animated:NO];
}
```

### 获取该食谱的代码

要查找此食谱的完整示例项目，请打开浏览器访问 https://github.com/erica/iOS-7-Cookbook 并进入第 12 章的文件夹。

## 食谱：向核心数据表格视图添加编辑功能

你已经看到表格视图如何很好地整合静态数据。现在是将该技术提升到下一个层次的时候了。食谱 12-3 演示了如何为表格展示和支撑表格的核心数据存储添加编辑功能。

这个食谱的大部分代码看起来应该很熟悉。它的代码基于你在第 9 章“创建和管理表格视图”中阅读过的基本编辑。用户通过轻点 + 添加新行，通过滑动手势或进入编辑模式删除行。所有其他功能，包括搜索表格和章节索引，都保持原样。

在这个食谱中，新数据加载自一组虚假联系人，由 fakenamegenerator.com 提供。当用户轻点 + 时，应用程序会从其集合中将一个随机姓名加载到数据库中。

为了将表格编辑引入核心数据领域，你应进行许多适应性修改。在构建你的表格实现时，应考虑的议题包括撤销/重做支持、用户控制限制以及使用控制器委托进行数据更新。

### 添加撤销/重做支持

核心数据惊人地简化了表格撤销/重做支持。它提供这些操作的自动支持，并且需要的编程工作量很少。通过创建核心数据上下文时分配一个撤销管理器来添加此支持：

```objc
_context = [[NSManagedObjectContext alloc] init];
_context.persistentStoreCoordinator = persistentStoreCoordinator;
_context.undoManager = [[NSUndoManager alloc] init];
_context.undoManager.levelsOfUndo = 999;
```

与所有其他撤销/重做支持一样，主要控制器必须在屏幕显示时成为第一响应者。标准的第一响应者方法组包括 canBecomeFirstResponder（返回 YES）、viewDidAppear:（控制器视图

