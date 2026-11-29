```
```objc
CGFloat maxHeight = [self maxItemHeightForSection:section];
CGFloat fullHeight = headerExtent + footerExtent +
verticalInsetExtent + maxHeight;
CGFloat fullWidth = [self fullWidthForSection:section];
return CGSizeMake(fullMidht, fullHeight);
}
```
```

```
```objc
// How far is each item offset within the section
- (CGFloat)horizontalInsetForItemAtIndexPath:(NSIndexPath *)indexPath
{
CGFloat horizontalInsets = [self insetsForSection:indexPath.section];
CGFloat horizontalOffset = insets.left;
for (int i = 0; i < indexPath.item; ++)
{
CGSize itemSize = [self sizeForItemAtIndexPath:
INDEXPATH(indexPath.section, i)];
horizontalOffset += (itemSize.width +
[self itemSpacingForSection:indexPath.section]);
}
return horizontalOffset;
}
```
```

```
```objc
// How far is each item down
- (CGFloat)verticalInsetForItemAtIndexPath:(NSIndexPath *)indexPath
{
CGSize thisItemSize = [self sizeForItemAtIndexPath:indexPath];
CGFloat verticalOffset = 0.0f;
```
```

```
```objc
// Previous sections
for (int i = 0; i < indexPath.section; i++)
{
verticalOffset += [self fullSizeForSection:i].height;
}
```
```

```
```objc
// Header
CGFloat headerExtent = (self.scrollDirection ==
UICollectionViewScrollDirectionHorizontal ?
self.headerReferenceSize.width :
self.headerReferenceSize.height;
verticalOffset += headerExtent;
```
```

```
```objc
// Top inset
UIEdgeInsets insets = [self insetsForSection:indexPath.section];
verticalOffset += insets.top;
```
```

```
```objc
// Vertical centering
CGFloat maxHeight =
[self maxItemHeightForSection:indexPath.section];
```
```