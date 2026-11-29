
该布局根据每个项目的索引路径计算其位置。此演示使用单个分区，项目在该分区内的顺序（即它是第三个还是第五个项目）决定了它沿圆周的进度：

```
CGFloat progress = (float)item / (float)numberOfItems;
CGFloat theta = 2.0f * M_PI * progress;
```

你可以轻松地将此扩展到任何形状或路径，只要其进度可以归一化到 [0.0, 1.0] 范围内。对于圆形，这从 0 到 2 pi。螺旋线可能延伸到 3、4 甚至 5 pi。对于贝塞尔曲线，你沿着定义曲线的任意控制点迭代，并根据需要在它们之间进行插值。

## 创建与删除动画

配方 10-6 中特别值得关注的是那些为新建项目指定初始属性、为新建删除项目指定最终属性的方法。这些属性使你的集合视图能够在这些项目被添加或移除后，从上一个布局到新布局对项目创建和删除进行动画。

在此配方中，与 Apple 的原始示例代码一样，新项目从圆心处透明开始，并在移动到指定位置时淡入显示。被删除的项目会缩小、淡出并移动到中心。运行示例代码时，你会看到这些动画生效。

关于 initialLayoutAttributesForAppearingItemAtIndexPath: 和 finalLayoutAttributesForDisappearingItemAtIndexPath: 方法的文档充其量令人困惑；它暗示这些方法只会对插入和删除的项目调用。实际上，起始和结束属性请求会对所有项目调用，而不仅仅是添加和删除的项目。因此，配方 10-6 将项目分类到集合中：添加的索引路径和删除的索引路径。它将自定义插入和删除属性限制在这些项目上。

这种机制提供了一种为所有项目设置布局属性动画的方式，使你能够根据需要添加额外动画。例如，当新项目插入到第 3 行时，你可以让一个对象从第 3 行末尾移动到第 4 行开头。这种方法允许你让单元格先动画到屏幕外、位于第 3 行右侧，然后再从第 4 行左侧进入屏幕，而不是默认行为那样从旧位置沿对角线移动到新位置。

## 驱动圆形布局

此配方对 Apple 的原始示例做了多处修改。一方面，配方 10-6 使用添加和删除栏按钮，而不是手势。另一方面，每个视图都是独特的，并可通过其颜色识别。配方 10-6 不是删除“任意项目”或添加“某些项目”，而是使用选择。用户选择一个项目来关注。该选择控制删除哪个项目（所选项目）或新项目应添加在哪里（紧跟在所选项目之后）。

以下删除代码检索当前选中的项目，删除它，并选择下一个项目。然后，它根据当前屏幕上有多少个项目来启用或禁用添加和删除按钮：

```
- (void)delete
{
    if (count == 0) return;

    // Decrement the number of onscreen items
    count--;

    // Determine which item to delete
    NSArray *selectedItems =
        [self.collectionView indexPathsForSelectedItems];
    NSInteger itemNumber = selectedItems.count ?
        ((NSIndexPath *)selectedItems[0]).item : 0;

    NSIndexPath *itemPath =
        [NSIndexPath indexPathForItem:itemNumber inSection:0];

    // Perform deletion
    [self.collectionView performBatchUpdates:^{
        [self.collectionView deleteItemsAtIndexPaths:@[itemPath]];
    } completion:^(BOOL done) {
        if (count > 0) {
            [self.collectionView selectItemAtIndexPath:
                [NSIndexPath indexPathForItem:
                    MAX(0, itemNumber - 1) inSection:0]
                animated:NO
                scrollPosition:UICollectionViewScrollPositionNone];
            self.navigationItem.rightBarButtonItem.enabled =
                (count > 0);
            self.navigationItem.leftBarButtonItem.enabled =
                (count < (IPAD ? 20 : 8));
        }
    });
}
```

在现实世界中，添加和删除可互换视图的用例非常少，但具有意义的视图有很多用例。这些修改提供了一个更可靠的起点，可将此配方扩展到实际应用中。

## 布局

图 10-8 展示了配方 10-6 构建的布局。随着用户添加新项目，圆形会变得越来越拥挤，最多在 iPad 上为 20 个项目，在 iPhone 上为 8 个项目。你可以轻松修改添加和删除方法中的这些限制，以匹配特定应用的视图大小。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_455_0.png)

图 10-8 这个圆形布局流程的灵感来自 Apple 提供的示例代码，并得益于开发者 Greg Hartstein 的努力。

## 配方 10-6 以圆形布局视图

```
@implementation CircleLayout
{
    NSInteger numberOfItems;
    CGPoint centerPoint;
    CGFloat radius;

    NSMutableArray *insertedIndexPaths;
    NSMutableArray *deletedIndexPaths;
}

// Calculate and save off the current state
- (void)prepareLayout
{
    [super prepareLayout];

    CGSize size = self.collectionView.frame.size;
    numberOfItems =
        [self.collectionView numberOfItemsInSection:0];
    centerPoint =
        CGPointMake(size.width / 2.0f, size.height / 2.0f);
    radius = MIN(size.width, size.height) / 3.0f;

    insertedIndexPaths = [NSMutableArray array];
    deletedIndexPaths = [NSMutableArray array];
}

// Fix the content size to the frame size
- (CGSize)collectionViewContentSize
{
    return self.collectionView.frame.size;
}

// Calculate position for each item
- (UICollectionViewLayoutAttributes *)layoutAttributesForItemAtIndexPath:(NSIndexPath *)path
{
    UICollectionViewLayoutAttributes *attributes =
        [UICollectionViewLayoutAttributes layoutAttributesForCellWithIndexPath:path];

    CGFloat progress = (float)path.item / (float)numberOfItems;
    CGFloat theta = 2.0 * M_PI * progress;
    CGPoint centerPoint = CGPointMake(self.centerPoint.x + radius * cos(theta),
                                      self.centerPoint.y + radius * sin(theta));
    attributes.size = self.itemSize;
    attributes.center = centerPoint;

    return attributes;
}

// Calculate layouts for all items
- (NSArray *)layoutAttributesForElementsInRect:(CGRect)rect
{
    NSMutableArray *attributes = [NSMutableArray array];
    for (NSInteger index = 0; index < numberOfItems; index++)
    {
        NSIndexPath *indexPath =
            [NSIndexPath indexPathForItem:index inSection:0];
        [attributes addObject:
            [self layoutAttributesForItemAtIndexPath:indexPath]];
    }
    return attributes;
}

// Build insertion and deletion collections from updates
- (void)prepareForCollectionViewUpdates:(NSArray *)updates
{
    [super prepareForCollectionViewUpdates:updates];

    for (UICollectionViewUpdateItem *updateItem in updates)
    {
        if (updateItem.updateAction ==
            UICollectionUpdateActionInsert)
            [insertedIndexPaths
                addObject:updateItem.indexPathAfterUpdate];
        else if (updateItem.updateAction ==
            UICollectionUpdateActionDelete)
            [deletedIndexPaths
                addObject:updateItem.indexPathBeforeUpdate];
    }
}

// Establish starting attributes for added item
// (UICollectionViewLayoutAttributes *)
- (UICollectionViewLayoutAttributes *)
    insertionAttributesForItemAtIndexPath:(NSIndexPath *)itemIndexPath
{
    UICollectionViewLayoutAttributes *attributes =
        [self layoutAttributesForItemAtIndexPath:itemIndexPath];
    attributes.alpha = 0.0;
    attributes.center = centerPoint;
    return attributes;
}

// Establish final attributes for deleted item
// (UICollectionViewLayoutAttributes *)
- (UICollectionViewLayoutAttributes *)
    deletionAttributesForItemAtIndexPath:(NSIndexPath *)itemIndexPath
{
    UICollectionViewLayoutAttributes *attributes =
        [self layoutAttributesForItemAtIndexPath:itemIndexPath];
    attributes.alpha = 0.0;
    attributes.center = centerPoint;
    attributes.transform3D = CATransform3DMakeScale(0.1, 0.1, 1.0);
    return attributes;
}

// Handle insertion animation for all items
// (UICollectionViewLayoutAttributes*)
- (UICollectionViewLayoutAttributes *)
    initialLayoutAttributesForAppearingItemAtIndexPath:(NSIndexPath *)indexPath
{
    return [insertedIndexPaths containsObject:indexPath] ?
        [self insertionAttributesForItemAtIndexPath:indexPath] :
        [super initialLayoutAttributesForAppearingItemAtIndexPath:
            indexPath];
}

// Handle deletion animation for all items
// (UICollectionViewLayoutAttributes*)
```
