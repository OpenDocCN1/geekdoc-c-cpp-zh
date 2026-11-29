

- (CGSize)collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
    referenceSizeForFooterInSection:(NSInteger)section
{
    return self.useFooters ? CGSizeMake(60.0f, 30.0f) : CGSizeZero;
}

#pragma mark Data Source
// Number of sections total
- (NSInteger)numberOfSectionsInCollectionView:
    (UICollectionView *)collectionView
{
    return self.numberOfSections;
}

// Number of items per section
- (NSInteger)collectionView:(UICollectionView *)collectionView
    numberOfItemsInSection:(NSInteger)section
{
    return self.itemsInSection;
}

// Dequeue and prepare a cell
- (UICollectionViewCell *)collectionView:(UICollectionView *)collectionView
    cellForItemAtIndexPath:(NSIndexPath *)indexPath
{
    UICollectionViewCell *cell = [self.collectionView
        dequeueReusableCellWithReuseIdentifier:@"cell"
        forIndexPath:indexPath];
    cell.backgroundColor = [UIColor whiteColor];
    cell.selectedBackgroundView =
        [[[UIView alloc] initWithFrame:CGRectZero]];
    cell.selectedBackgroundView.backgroundColor =
        [[UIColor blackColor] colorWithAlphaComponent:0.5f];
    return cell;
}

// If using headers and footers, dequeue and prepare a view
- (UICollectionReusableView *)collectionView:(UICollectionView *)collectionView
    viewForSupplementaryElementOfKind:(NSString *)kind
    atIndexPath:(NSIndexPath *)indexPath
{
    if (kind == UICollectionElementKindSectionHeader)
{
    UICollectionReusableView *header = [self.collectionView
    dequeueReusableSupplementaryViewOfKind:
    UICollectionElementKindSectionHeader
    withReuseIdentifier:@"header" forIndexPath:indexPath];
    header.backgroundColor = [UIColor blackColor];
    return header;
}
else if (kind == UICollectionElementKindSectionFooter)
{
    UICollectionReusableView *footer = [self.collectionView
    dequeueReusableSupplementaryViewOfKind:
    UICollectionElementKindSectionFooter
    withReuseIdentifier:@"footer" forIndexPath:indexPath];
    footer.backgroundColor = [UIColor darkGrayColor];
    return footer;
}

return nil;
}

#pragma mark Delegate methods
- (void)collectionView:(UICollectionView *)aCollectionView
didSelectItemAtIndexPath:(NSIndexPath *)indexPath
{
    NSLog(@"Selected %@", indexPath);
}

- (void)collectionView:(UICollectionView *)aCollectionView
didDeselectItemAtIndexPath:(NSIndexPath *)indexPath
{
    NSLog(@"Deselected %@", indexPath);
}

#pragma mark Setup
- (void)viewDidLoad
{
    [super viewDidLoad];
    // Register any cell and header/footer classes for re-use queues
    [self.collectionView
    registerClass:[UICollectionViewCell class]
    forCellWithReuseIdentifier:@"cell"];

    [self.collectionView
    registerClass:[UICollectionReusableView class]
    forSupplementaryViewOfKind:UICollectionElementKindSectionHeader
    withReuseIdentifier:@"header"];

    [self.collectionView
    registerClass:[UICollectionReusableView class]
    forSupplementaryViewOfKind:UICollectionElementKindSectionFooter
    withReuseIdentifier:@"footer"];
    self.collectionView.backgroundColor = [UIColor lightGrayColor];
    // Allow users to select/deselect items by tapping
    self.collectionView.allowsMultipleSelection = YES;
}

- (instancetype)initWithCollectionViewLayout:(UICollectionViewLayout *)layout
{
    self = [super initWithCollectionViewLayout:layout];
    if (self)
    {
        // Set some reasonable defaults
        self.useFooters = NO;
        self.useHeaders = NO;
        self.numberOfSections = 1;
        self.itemsInSection = 1;
    }
    return self;
}
@end

// From the application delegate
- (BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    _window = [[UIWindow alloc]
    initWithFrame:[[UIScreen mainScreen] bounds]];
    _window.tintColor = [COOKBOOK_PURPLE_COLOR];
    // Create the layout and then pass to our collection VC
    UICollectionViewFlowLayout *layout =
    [[UICollectionViewFlowLayout alloc] init];
    TestBedViewController *tbc = [[TestBedViewController alloc]
    initWithCollectionViewLayout:layout];
    tbc.edgesForExtendedLayout = UIRectEdgeNone;
    // Configure layout and collection view properties
    layout.itemSize = CGSizeMake(50.0f, 50.0f);
    layout.sectionInset =
    UIEdgeInsetsMake(10.0, 10.0f, 50.0f, 10.0f);
    layout.scrollDirection =
    UICollectionViewScrollDirectionVertical;
    layout.minimumLineSpacing = 10.0f;
    layout.minimumInteritemSpacing = 10.0f;
    tbc.numberOfSections = 10;
    tbc.itemsInSection = 12;
    tbc.useHeaders = YES;
    tbc.useFooters = YES;

    UINavigationController *nav = [[UINavigationController alloc]
        initWithRootViewController:tbc];
    _window.rootViewController = nav;
    [_window makeKeyAndVisible];
    return YES;
}

## 获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 10 章对应的文件夹。

## 配方：自定义单元格

配方 10-1 创建统一尺寸的对象，但你的集合没有理由不能填充任意尺寸的项目。流布局允许你创建丰富得多的呈现方式，如图 10-4 所示。配方 10-2 通过创建自定义单元格来调整其集合视图，以提供这种增强版呈现。这些单元格添加了图像视图，而图像的大小驱动“索引路径处项目的大小”回调到集合视图的数据源：

```
- (CGSize)collectionView:(UICollectionView *)collectionView layout:(UICollectionViewLayout *)collectionViewLayout sizeForItemAtIndexPath:(NSIndexPath *)indexPath
{
    UIImage *image = artDictionary[indexPath];
    return image.size;
}
```

要创建自定义单元格，请子类化 UICollectionViewCell，并将任何新视图添加到单元格的 contentView 中。本配方添加一个图像视图子视图，并通过 imageView 属性将其暴露出来。提供单元格时，数据源会将自定义图像添加到图像视图中，布局委托则指定它们的大小。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_444_0.png)

图 10-4 流布局适用于呈现不同高度和宽度的项目，而不仅仅是基本网格。

## 配方 10-2 自定义集合视图单元格

```
@interface ImageCell : UICollectionViewCell
@property (nonatomic) UIImageView *imageView;
@end

@implementation ImageCell
- (instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self)
    {
        _imageView = [[UIImageView alloc] initWithFrame:
                      CGRectInset(self.bounds, 4.0f, 4.0f)];
        _imageView.autoresizingMask =
        UIViewAutoresizingFlexibleWidth |
        UIViewAutoresizingFlexibleHeight;
        [self.contentView addSubview:_imageView];
    }
    return self;
}
@end
```

获取本配方的代码

要查找本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后进入第 10 章对应的文件夹。

## 配方：滚动水平列表

集合视图提供了创建水平滚动列表的能力，这是仅垂直滚动的表格视图的对应物。要实现这一点，你需要考虑几件事，主要是流布局在默认状态下会自然地对分区进行换行。参见图 10-5。它展示了两个集合视图，二者都水平滚动。上方图像由一个包含 100 个项目的分区组成；下方则有 100 个分区，每个分区包含一个项目。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_445_0.png)

图 10-5 上方：一个包含 100 个项目的分区。下方：100 个分区，每个分区包含一个项目。

你可以通过添加较大的左右分区边距来强制上方布局不换行，但让它们正确工作很麻烦；这些边距取决于设备和方向。为每个分区分配一个项目是简单得多的解决方案，并且无论尺寸如何都能确保项目排成单行。

配方 10-3 将水平滚动集合创建为独立视图，而不是视图控制器。这种方法允许将该视图作为子视图嵌入，从而巧妙地避免图 10-5（下方）所示屏幕底部的大片空白区域。

本配方的 InsetCollectionView 类提供自己的数据源，并将其集合视图作为只读属性暴露出来，以允许客户端提供委托。图 10-6 展示了本配方的实际效果，提供了一个嵌入式水平滚动列表。

本章后面出现的配方 10-8 引入了一个完全自定义的布局子类，提供真正的网格布局。配方 10-3 提供了一个便捷捷径，用于使用随附的默认流布局。此外，它还演示了如何在预构建控制器的上下文之外创建集合视图。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_446_0.png)

图 10-6 配方 10-3 创建了一个可嵌入的水平滚动集合视图。

## 配方 10-3 水平滚动器集合视图

```
@interface InsetCollectionView : UIView

@protocol InsetCollectionViewDataSource;

@property (strong, readonly) UICollectionView *collectionView;
```

