

![](img/7fb1770b24e24978c260ab0c4aeba5d4_542_0.png)

图 12-3 配方 12-4 构建了一个由 Core Data 驱动的集合视图。

数据源方法都从表格视图版本更新为集合视图版本。有些只需稍作改动。分区数量和每个分区项目数的方法换成了集合视图的对应方法，而其内部实现基本保持不变。

另一些则经历了更大的改造。cell-for-item 方法得到了彻底重写，因为单元格的构建是为了展示图像，而不是用文本填充标题。配方 12-4 不包含搜索视图控制器以及索引视图和头部回调。最后，配方 12-4 添加了一个自定义单元格尺寸布局方法，使每个视图的尺寸与其内嵌图像的尺寸相匹配。该布局是集合视图中的一个重要组成部分，但在表格视图中并不需要。

编辑操作也受到影响，不再围绕单元格动画展开。配方 12-4 没有通过基于表格的 commitEditingStyle 方法来提供删除支持，而是添加了一个独立的 deleteItem 方法，与配方 12-3 中使用的 addItem 方法相对应。

右侧用于在表格中进入和退出编辑模式的栏按钮，现在变成了一个 Delete 按钮，只要集合视图中选中了任何项目，它就会启用。导航栏中其余提供撤销和重做支持的项目，以及支撑它们的那些方法，从表格视图到集合视图的迁移保持不变。

其他部分没有太多变化，这正是你在 MVC 开发中所预期的。Core Data 模型方法与配方 12-3 中使用的完全相同。UIKit 提供的视图都是现成的组件。只有控制器部分需要或接受了更新，这使得这次重构练习变得简单。

## 配方 12-4 Core Data 集合视图

```
#pragma mark Data Source
// Return the number of sections
- (NSInteger)numberOfSectionsInCollectionView:
    (UICollectionView *)collectionView
{
    if (dataHelper.numberOfEntities == 0) return 0;
    return dataHelper.fetchedResultsController.sections.count;
}

// Return the number of items per section
- (NSInteger)collectionView:(UICollectionView *)collectionView
    numberOfItemsInSection:(NSInteger)section
{
    id <NSFetchedResultsSectionInfo> sectionInfo =
        dataHelper.fetchedResultsController.sections[section];
    return sectionInfo.numberOfObjects;
}

// This method builds images into collection view cells
- (UICollectionViewCell *)collectionView:
    (UICollectionView *) aCollectionView
    cellForItemAtIndexPath:(NSIndexPath *)indexPath
{
    UICollectionViewCell *cell = [self.collectionView
        dequeueReusableCellWithReuseIdentifier:@"cell"
        forIndexPath:indexPath];
    Person *person = [dataHelper.fetchedResultsController
        objectAtIndexPath:indexPath];
    UIImage *image = [UIImage imageWithData:person.imageData];
    cell.backgroundColor = [UIColor clearColor];
    UIImageView *imageView = (UIImageView *)[cell.contentView viewWithTag:IMAGEVIEW_TAG];
    if (!imageView) {
        imageView = [[UIImageView alloc] initWithImage:image];
        imageView.tag = IMAGEVIEW_TAG;
        [cell.contentView addSubview:imageView];
    }
    imageView.frame = CGRectMake(0.0f, 10.0f, image.size.width, image.size.height);
    imageView.image = image;

    cell.selectedBackgroundView = [[UIView alloc] init];
    cell.selectedBackgroundView.backgroundColor = [UIColor redColor];

    return cell;
}
```

```
// Return the size for layout
- (CGSize)collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
    sizeForItemAtIndexPath:(NSIndexPath *)indexPath
{
    Person *person = [dataHelper.fetchedResultsController
        objectAtIndexPath:indexPath];
    UIImage *image = [UIImage imageWithData:person.imageData];
    return CGSizeMake(image.size.width, image.size.height + 20.0f);
}
```

```
#pragma mark Delegate methods
- (void)collectionView:(UICollectionView *)aCollectionView
    didSelectItemAtIndexPath:(NSIndexPath *)indexPath
{
    [self setBarButtonItems];
}
```

```
#pragma mark Editing and Undo
- (void)setBarButtonItems
{
    // Delegate requires a selected item
    self.navigationItem.rightBarButtonItem.enabled =
        (self.collectionView.indexPathsForSelectedItems.count != 0);
}

// Set up undo/redo items
UIBarButtonItem *undo =
    SYSBARBUTTON_TARGET(UIBarButtonSystemItemUndo,
        self.dataHelper.context.undoManager, @selector(undo));
undo.enabled = self.dataHelper.context.undoManager.canUndo;
UIBarButtonItem *redo =
    SYSBARBUTTON_TARGET(UIBarButtonSystemItemRedo,
        self.dataHelper.context.undoManager, @selector(redo));
redo.enabled = self.dataHelper.context.undoManager.canRedo;
UIBarButtonItem *add =
    SYSBARBUTTON(UIBarButtonSystemItemAdd, @selector(addItem));
self.navigationItem.leftBarButtonItems = @[add, undo, redo];
```

```
// Refresh the data, update the view
- (void)refresh
{
    [dataHelper fetchData];
    dataHelper.fetchedResultsController.delegate = self;
    [self.collectionView reloadData];
    [self performSelector:@selector(setBarButtonItems)
        withObject:nil afterDelay:0.0];
}

- (void)controllerDidChangeContent:
    (NSFetchedResultsController *)controller
{
    // Respond to data change from undo controller
    // [self refresh];
}
```

```
// Add a new item
- (void)addItem
{
    NSUndoManager *manager = dataHelper.context.undoManager;
    [manager beginUndoGrouping];
    {
        Person *person = (Person *)[dataHelper newObject];
        [self setupNewPerson:person];
    }
    [manager endUndoGrouping];
    [manager setActionName:@"Add"];
    [dataHelper save];
    [self refresh];
}
```

```
// Delete the selected item
- (void)deleteItem
{
    if (self.collectionView.indexPathsForSelectedItems.count == 0)
        return;
    NSIndexPath *indexPath =
        self.collectionView.indexPathsForSelectedItems[0];
    NSManagedObject *object =
        [dataHelper fetchedResultsController
            objectAtIndexPath:indexPath];
    NSUndoManager *manager = dataHelper.context.undoManager;
    [manager beginUndoGrouping];
    {
        [dataHelper.context deleteObject:object];
    }
    [manager endUndoGrouping];
    [manager setActionName:@"Delete"];
    [dataHelper save];
    [self refresh];
}
```

```
#pragma mark Setup
- (void)viewDidLoad
{
    [super viewDidLoad];
    [self.collectionView registerClass:
        [UICollectionViewCell class]
        forCellWithReuseIdentifier:@"Cell"];

    self.collectionView.backgroundColor =
        [UIColor lightGrayColor];
    self.collectionView.allowsMultipleSelection = NO;
    self.collectionView.allowsSelection = YES;

    self.navigationItem.leftBarButtonItem =
        SYSBARBUTTON(UIBarButtonSystemItemAdd,
            @selector(addItem));
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Delete", @selector(deleteItem));
    self.navigationItem.rightBarButtonItem.enabled = NO;
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook，然后进入第 12 章对应的文件夹。

## 小结

当你使用表格视图和集合视图时，Core Data 提供了完美的后台技术支撑。它提供了易于使用的模型支持，可以轻松集成到 UIKit 数据源中。本章只是让你初步领略 Core Data 的能力。这些配方向你展示了如何为托管对象模型设计和实现基本的 Core Data 支持。你读到了如何定义模型以及实现获取请求。你看到了如何添加对象、修改对象、删除对象和保存对象。你了解了谓词和撤销操作。读完本章后，这里有几条最终的想法供你带走：

-   如果你没有将 Core Data 与表格视图和集合视图一起使用，你就错过了一种最优雅的数据填充与控制方式。
-   使用 Core Data 时，你并不局限于可滚动的内容视图。使用 Core Data 可以保存任何类型的表格信息。它提供了一种关系型数据库解决方案，其能力远远超出大多数应用的需求。
-   始终为撤销/重做支持做设计。即使你认为不会马上需要它，提前完成这项工作也能让你以后添加功能。我们并不是摇一摇撤销的忠实拥趸，但它提供了一种无需按钮的方式，可将此功能集成到原本设计过度的界面中。
-   谓词是我们最喜欢的 SDK 特性之一。花些时间学习如何构造它们，并将它们用于各种对象，例如数组和集合，而不仅仅用于 Core Data。
-   iCloud 在 Core Data 与无处不在的数据之间提供了一种诱人的匹配，将 iOS 数据扩展到用户的桌面、他的每一台设备，以及整个云端。尽管过去由于稳定性及相关问题，Core Data 与 iCloud 的集成饱受诟病，但苹果坚持认为 iOS 7 包含了急需的改进。查阅 UIManagedDocument 以了解更多关于 iCloud 与 Core Data 集成的信息。
-   Core Data 的能力远远超出你在本章中看到的基础配方。请参阅 Tim Isted 和 Tom Harrington 所著的《Core Data for iOS: Developing Data-Driven Applications for the iPad, iPhone, and iPod touch》（Addison-Wesley Professional），以深入了解 Core Data 及其特性。

