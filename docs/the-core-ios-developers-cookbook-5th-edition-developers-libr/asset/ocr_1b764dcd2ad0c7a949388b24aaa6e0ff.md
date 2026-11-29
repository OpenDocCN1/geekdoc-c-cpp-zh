# Header and Footer Sizing

The headerReferenceSize and footerReferenceSize properties define how wide or how high header and footer items should be. Notice the difference between the extents for these items in Figure 10-3 in the top two and bottom two screen shots. The horizontal flow at the top uses the top uses 60-point-wide spacing for these two items. The vertical flow at the bottom uses 30-point-high spacing. Although you supply a full CGSize to these properties, the layout uses only one field at any time, based on the flow direction. For horizontal flow, it’s the width field; for vertical flow, it’s the height.

Here are the two callbacks used to generate the Figure 10-3 layouts. They return complete size structures even though only one field is used at any time. If the delegate does not implement these methods, the flow layout object uses the property values above:

```
- (CGSize) collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
referenceSizeForHeaderInSection:(NSInteger)section
{
    return CGSizeMake(60.0f, 30.0f);
}
```

```
- (CGSize) collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
referenceSizeForFooterInSection:(NSInteger)section
{
    return CGSizeMake(60.0f, 30.0f);
}
```

# Insets

The two minimum spacing properties define how each in-section item relates to other items within a section. In contrast, the sectionInset property describes how the outer edges of a section add padding. This padding affects how sections relate to their optional headers and footers and how sections move apart from each other in general.

Edge insets consist of a set of (top, left, bottom, right) values. Figure 10-3 shows how this works with collection views. Each shot in Figure 10-3 presents a flow using the same edge insets of 50 points at the top, 30 points at the bottom, and 10 points left and right:

```
UIEdgeInsetsMake(50.0f, 10.0f, 30.0f, 10.0f)
```

The top screens show a horizontal flow and the bottom screens a vertical flow. In each case, you see how the insets affect layout. The insets pad the content items from their enclosing container. In the horizontal flow, the content items adjust vertically from the top of the collection view to allow for the top spacing and horizontally from the header and footer. In the vertical flow, the padding of the content items happens below the header and above the footer. Similarly, the left and right spacing are incorporated between the edges of the collection view and the contained items.