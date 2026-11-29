![](bbox=[0.183, 0.102, 0.843, 0.463])

Figure 10-8 This circle layout flow is inspired by sample code provided by Apple and was encouraged by the efforts of developer Greg Hartstein.

# Recipe 10-6 Laying Out Views in a Circle

```
@implementation CircleLayout
{
    NSInteger numberOfItems;
    CGPoint centerPoint;
    CGfloat radius;

    NSMutableArray *insertedIndexPaths;
    NSMutableArray *deletedIndexPaths;
}

// Calculate and save off the current state
// -(void)prepareLayout
{
    [super prepareLayout];

    CGSize size = self.collectionView.frame.size;
    numberOfItems =
        [self.collectionView numberOfItemsInSection:0];
    centerPoint =
        CGPointMake(size.width / 2.0f, size.height / 2.0f);
    radius = MIN(size.width, size.height) / 3.0f;
}
```