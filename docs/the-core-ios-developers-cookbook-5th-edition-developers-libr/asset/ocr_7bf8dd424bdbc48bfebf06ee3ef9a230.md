```
forSupplementaryViewOfKind:UICollectionElementKindSectionFooter
withReuseIdentifier:@"footer"];
self.collectionView.backgroundColor = [UIColor lightGrayColor];
// Allow users to select/deselect items by tapping
self.collectionView.allowsMultipleSelection = YES;
}
```

```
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
```

```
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
```