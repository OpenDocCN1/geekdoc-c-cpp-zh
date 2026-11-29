
finalLayoutAttributesForDisappearingItemAtIndexPath:
(NSIndexPath*)indexPath
{
return [deletedIndexPaths containsObject:indexPath] ?
[self deletionAttributesForItemAtIndexPath:indexPath] :
[super finalLayoutAttributesForDisappearingItemAtIndexPath:
indexPath];
}
@end

## 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 10 章的文件夹。

## 配方：向布局添加手势

配方 10-7 在配方 10-6 的基础上，添加了可调整呈现布局的交互式手势。它使用两个识别器，一个捏合识别器和一个旋转识别器，使用户能够缩放和旋转视图圆环。这些项目被设置为同时识别，因此用户可以同时进行捏合和旋转。

旋转识别器使用比捏合识别器稍微复杂一点的方法。与捏合值不同，旋转是相对的。你旋转的是一个量，而不是转到某个特定角度。为了适应这一点，配方 10-7 实现了回调来处理两种状态。第一个在旋转发生时被调用，更新呈现以匹配每次移动。第二个在手势结束时重置旋转基线，因此下一次交互将从上次中断的地方继续：

```objective-c
- (void)pinch:(UIPinchGestureRecognizer *)pinchRecognizer
{
CircleLayout *layout =
(CircleLayout *)self.collectionView.collectionViewLayout;
[layout scaleTo:pinchRecognizer.scale];
[layout invalidateLayout];
}
```

```objective-c
- (void)rotate:(UIRotationGestureRecognizer *)rotationRecognizer
{
CircleLayout *layout =
(CircleLayout *)self.collectionView.collectionViewLayout;
if (rotationRecognizer.state == UIGestureRecognizerStateEnded)
[layout rotateTo:rotationRecognizer.rotation];
else
[layout rotateBy:rotationRecognizer.rotation];
[layout invalidateLayout];
}
```

注意这些回调如何使布局失效，从而实时更新呈现。由于图形负载较高，此配方最好在设备上进行测试。

配方 10-7 通过调整视图半径（它从最小 0.5 倍缩放到最大 1.3 倍原始布局）和布局的起始角度来计算用户手势对布局的影响，起始角度最初为 0 度，但每次旋转更新时都会调整。缩放后的半径和调整后的角度值构成新呈现的基础。

## 配方 10-7 向集合视图布局添加手势

```objective-c
// Intermediate rotation
// (void)rotateBy:(CGFloat)theta
{
    currentRotation = theta;
}

// Final rotation
// (void)rotateTo:(CGFloat)theta
{
    rotation += theta;
    currentRotation = 0.0f;
}

// Scaling
// (void)scaleTo:(CGFloat)factor
{
    scale = factor;
}

// Calculate position for each item
// (UICollectionViewLayoutAttributes *)
layoutAttributesForItemAtIndexPath:(NSIndexPath *)path
{
    UICollectionViewLayoutAttributes *attributes =
    [UICollectionViewLayoutAttributes
    layoutAttributesForCellWithIndexPath:path];

    CGFloat progress = (float) path.item / (float) numberOfItems;
    CGFloat theta = 2.0f * M_PI * progress;

    // Update the scaling and rotation to match the current gesture
    CGFloat scaledRadius = MIN(MAX(scale, 0.5f), 1.3f) * radius;
    CGFloat rotatedTheta = theta + rotation + currentRotation;

    // Calculate the new positions
    CGFloat xPosition =
    centerPoint.x + scaledRadius * cos(rotatedTheta);
    CGFloat yPosition =
    centerPoint.y + scaledRadius * sin(rotatedTheta);

    attributes.size = {self itemSize};
    attributes.center = CGPointMake(xPosition, yPosition);
    return attributes;
}
@end
```

## 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 10 章的文件夹。

## 配方：创建真正的网格布局

默认流布局会对其行进行换行，以适应仅沿一个方向移动的滚动视图。如果你愿意做数学计算——计算量相当大，而且并不容易——你可以创建一个自定义布局子类，显示一个可双向滚动且不对行进行换行的项目网格。图 10-9 展示了这样的布局。

配方 10-8 完全自定义其布局子类，重写 collectionViewContentSize 和 layoutAttributesForItemAtIndexPath:，以手动放置每个项目。此实现完全尊重所有间距请求和委托回调。相比之下，普通流布局会尝试在满足各种最小值的同时容纳项目。此布局精确使用这些值，但调整底层滚动视图的内容大小，以精确匹配尺寸需求。

配方 10-8 通过详尽计算每个布局元素来实现。然而，它不使用描述如何换行的行间距属性。这种网格呈现从不换行任何行，因此该配方完全忽略这一点。

此配方还添加了一个新的自定义布局属性 alignment。此属性控制每个网格行是在顶部、中心还是底部对齐。它通过查看整行的总高度，然后可选地偏移小于该高度的项目来实现这一点。

配方 10-8 包含完整的布局代码，让你了解完整自定义子类需要投入多少精力。当然，诀窍在于细节。尽可能广泛地在各种源对象上彻底测试布局。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_461_0.png)

图 10.9 此自定义布局网格使用户能够双向滚动。

## 配方 10-8 网格布局自定义

@implementation GridLayout

```objective-c
#pragma mark Items
// Does a delegate provide individual sizing?
- (BOOL)usesIndividualItemSizing
{
    return [self.collectionView.delegate respondsToSelector:
        @selector(collectionView:layout:sizeForItemAtIndexPath:)];
}

// Return cell size for an item
// (CGSize)sizeForItemAtIndexPath: (NSIndexPath *)indexPath
{
    CGSize itemSize = self.itemSize;
    if ([self usesIndividualItemSizing])
    {
        itemSize = [(id <UICollectionViewDelegateFlowLayout>)
            self.collectionView.delegate
            collectionView:self.collectionView
            layout:self sizeForItemAtIndexPath:indexPath];
    }
    return itemSize;
}
```

```objective-c
#pragma mark Insets
// Individual insets?
- (BOOL)usesIndividualInsets
{
    return [self.collectionView.delegate respondsToSelector:
            @selector(collectionView:layout:insetForSectionAtIndex:)];
}

// Return insets for section
// (UIEdgeInsets)insetsForSection:(NSInteger)section
{
    UIEdgeInsets insets = self.sectionInset;
    if ([self usesIndividualInsets])
    {
        insets = (id <UICollectionViewDelegateFlowLayout>)
        self.collectionView.delegate
        collectionView:self.collectionView
        layout:self insetForSectionAtIndex:section];
    }

    return insets;
}

#pragma mark Item Spacing
// Individual item spacing?
- (BOOL)usesIndividualItemSpacing
{
    return [self.collectionView.delegate respondsToSelector:
            @selector(collectionView:layout:
            minimumInteritemSpacingForSectionAtIndex:)];
}

// Return spacing for section
// (CGFloat)itemSpacingForSection:(NSInteger)section
{
    CGFloat spacing = self.minimumInteritemSpacing;
    if ([self usesIndividualItemSpacing])
    {
        spacing = (id <UICollectionViewDelegateFlowLayout>)
        self.collectionView.delegate
        collectionView:self.collectionView
        layout:self
        minimumInteritemSpacingForSectionAtIndex:section];
    }

    return spacing;
}

#pragma mark Layout Geometry
// Find the tallest subview
// (CGFloat)maxItemHeightForSection:(NSInteger)section
{
    CGFloat maxHeight = 0.0f;
    NSInteger numberOfItems =
    [self.collectionView numberOfItemsInSection:section];
    for (int i = 0; i < numberOfItems; i++) {
        NSIndexPath *indexPath = [INDEXPATH(section, i)];
        CGSize itemSize = [self sizeForItemAtIndexPath:indexPath];
        maxHeight = MAX(maxHeight, itemSize.height);
    }
    return maxHeight;
}
```

```objective-c
// "Horizontal" row-based extent from the start of the section to its end
// (CGFloat)fullWidthForSection: (NSInteger)section
{
    UIEdgeInsets insets = [self insetsForSection:section];
    CGFloat horizontalInsetExtent = insets.left + insets.right;
    CGFloat collectiveWidth = horizontalInsetExtent;

    NSInteger numberOfItems =
    [self.collectionView numberOfItemsInSection:section];
    for (int i = 0; i < numberOfItems; i++) {
        NSIndexPath *indexPath = INDEXPATH(section, i);
        CGSize itemSize = [self sizeForItemAtIndexPath:indexPath];
        collectiveWidth += itemSize.width;
        collectiveWidth += [self itemSpacingForSection:section];
    }

    // Take back one spacer, n-1 fence post
    collectiveWidth -= [self itemSpacingForSection:section];

    return collectiveWidth;
}

// Bounding size for each section
// (CGSize)fullSizeForSection: (NSInteger)section
{
    CGFloat headerExtent = [self.scrollDirection ==
    UICollectionViewScrollDirectionHorizontal ?
    self.headerReferenceSize.width :
    self.headerReferenceSize.height];
    CGFloat footerExtent = [self.scrollDirection ==
    UICollectionViewScrollDirectionHorizontal ?
    self.footerReferenceSize.width :
    self.footerReferenceSize.height];

    UIEdgeInsets insets = [self insetsForSection:section];
    CGFloat verticalInsetExtent = insets.top + insets.bottom;
```
