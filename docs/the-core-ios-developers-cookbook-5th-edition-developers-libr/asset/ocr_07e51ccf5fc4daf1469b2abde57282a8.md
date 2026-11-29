```
```
// Color updates
- (void)light:(id) sender {
    [self updateColor:[COOKBOOK_PURPLE_COLOR
        colorWithAlphaComponent:0.33f]();
}
- (void)medium:(id) sender {
    [self updateColor:[COOKBOOK_PURPLE_COLOR
        colorWithAlphaComponent:0.66f]();
}
- (void)dark:(id) sender {
    [self updateColor:COOKBOOK_PURPLE_COLOR];
}

// Resign first responder on pressing Done
- (void)done:(id) sender {
    {
        [[UIView currentResponder] resignFirstResponder];
    }
}

// Create a toolbar with each option available
// (instanceType)initWithFrame:(CGRect)aFrame
{
    self = [super initWithFrame:aFrame];
    if (self) {
        NSMutableArray *theItems = [NSMutableArray array];
        [theItems addObject:BARBUTTON(@"Light", @selector(light:))];
        [theItems addObject:SYSBARBUTTON(
            UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(@"Medium", @selector(medium:))];
        [theItems addObject:SYSBARBUTTON(
            UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(@"Dark", @selector(dark:))];
        [theItems addObject:SYSBARBUTTON(
            UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(@"Done", @selector(done:))];
        self.items = theItems;
    }
    return self;
}
@end
```
```

# **Get This Recipe's Code**

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 6.