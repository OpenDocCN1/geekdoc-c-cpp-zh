```
}
// Create a switch for the tab icon using standard Quartz
// and UIKit image calls
// (UIImage*)buildSwitch:(int)aBrightness
{
    CGRect rect = CGRectMake(0.0f, 0.0f, 30.0f, 30.0f);
    UIImage*beginImageContext [rect.size];
    UIBezierPath *path = [UIBezierPath
        bezierPathWithRoundedRect:rect cornerRadius:4.0f];
    [[UIColor blackColor] set];
    colorWithAlphaComponent:(float) aBrightness / 10.0f] set];
    [path fill];
    UIImage *image = UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();
    return image;
}
```

```
// The view controller consists of a background color
// and a tab bar item icon
// -(brightnessController *)initWithBrightness:(int)aBrightness
{
    self = [super init];
    brightness = aBrightness;
    self.title = [NSString stringWithFormat:@"%d%%",
        brightness * 10];
    self.tabBarItem =
    [[UITabBarItem alloc] initWithTitle:self.title
        image:[self buildSwitch:brightness] tag:0];
    self.view.autoresizesSubviews = YES;
    self.view.autoresizingMask =
    UIViewAutoresizingFlexibleWidth |
    UIViewAutoresizingFlexibleHeight;
    return self;
}
```

```
// Tint the background
// -(void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor =
    [UIColor colorWithWhite:(brightness / 10.0f) alpha:1.0f];
}
```

```
+ (id)controllerWithBrightness:(int)brightness
```