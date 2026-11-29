```
[layout rotateBy:rotationRecognizer.rotation];
[layout invalidateLayout];
}
```

Notice how these callbacks invalidate the layout so that the presentation is updated in real time. This recipe is best tested on-device due to the high graphical load.

Recipe 10.7 calculates the effect of user gestures on the layout by adjusting the view radius (it scales from a minimum of 0.5 to a maximum of 1.3 times the original layout) and the layout’s start angle, which is initially at 0 degrees but is adjusted each time the rotation updates. The scaled radius and the adjusted angle value form the basis for the new presentation.

# Recipe 10.7 Adding Gestures to Collection View Layouts

```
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
    // COFloat scaleRadius = MIN(MAX(scale, 0.5f), 1.3f) * radius;
    COFloat rotatedTheta = theta + rotation + currentRotation;
}
```