# Recipe: Image View Animations

In addition to displaying static pictures, the `UIImageView` class supports built-in animation sequences. After loading an array of image cels, you can tell instances to animate them. Recipe 4-12 shows how.

Start by creating an array populated by individual images loaded from files and assign this to the `UIImageView` instance’s `animationImages` property. Set `animationDuration` to the total loop time for displaying all the images in the array. Finally, begin animating by sending the `startAnimating` message. (There’s a matching `stopAnimating` method available for use as well.)

After you add the animating image view to your interface, you can place it into a single location, or you can animate it just as you would animate any other `UIView` instance.

# Recipe 4-12 Using UIImageView Animation

```
NSMutableArray *butterflies = [NSMutableArray array];

// Load the butterfly images
for (int i = 1; i <= 17; i++) {
    [butterflies addObject:[UIImage imageWithContentsOfFile:
        [[NSBundle mainBundle]
        pathForResource: [NSString stringWithFormat:@".bf_%d", i]
        ofType:@"png"]]];
}

// Create the view
UIImageView *butterflyView = [[UIImageView alloc]
    initWithFrame:CGRectMake(40.0f, 300.0f, 100.0f, 51.0f)];

// Set the animation cells and duration
butterflyView.animationImages = butterflies;
butterflyView.animationDuration = 0.75f;
[butterflyView startAnimating];

// Add the view to the parent
[self.view addSubview:butterflyView];
```

**Get This Recipe's Code**
To find this recipe’s full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 4.