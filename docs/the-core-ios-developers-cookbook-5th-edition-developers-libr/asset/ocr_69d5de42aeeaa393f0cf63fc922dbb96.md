```
if (updateItem.updateAction ==
    UICollectionUpdateActionInsert)
    [insertedIndexPaths
    addObject:updateItem.indexPathAfterUpdate];
else if (updateItem.updateAction ==
    UICollectionUpdateActionDelete)
    [deletedIndexPaths
    addObject:updateItem.indexPathBeforeUpdate];
}
```

```
// Establish starting attributes for added item
// (UICollectionViewLayoutAttributes *)
insertionAttributesForItemAtIndexPath:(NSIndexPath *)itemIndexPath
{
UICollectionViewLayoutAttributes *attributes =
    [self layoutAttributesForItemAtIndexPath:itemIndexPath];
attributes.alpha = 0.0;
attributes.center = centerPoint;
return attributes;
}
```

```
// Establish final attributes for deleted item
// (UICollectionViewLayoutAttributes *)
deletionAttributesForItemAtIndexPath:(NSIndexPath *)itemIndexPath
{
UICollectionViewLayoutAttributes *attributes =
    [self layoutAttributesForItemAtIndexPath:itemIndexPath];
attributes.alpha = 0.0;
attributes.center = centerPoint;
attributes.transform3D = CATransform3DMakeScale(0.1, 0.1, 1.0);
return attributes;
}
```

```
// Handle insertion animation for all items
// (UICollectionViewLayoutAttributes*)
initialLayoutAttributesForAppearingItemAtIndexPath:
(NSIndexPath *)itemIndexPath
{
return [insertedIndexPaths containsObject:indexPath] ?
    [self insertionAttributesForItemAtIndexPath:indexPath] :
    [super initialLayoutAttributesForAppearingItemAtIndexPath:
    indexPath];
}
```

```
// Handle deletion animation for all items
// (UICollectionViewLayoutAttributes*)
```