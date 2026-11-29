duration:). When interface orientation is evaluated in the update method to generate the appropriate constraints, it will be set correctly.

Recipe 5-5 uses a number of constraint macros that are detailed near the end of the chapter.

# Recipe 5-5 Updating View Constraints

```
-(void)updateViewControllerConstraints
{
    [self.view removeConstraints:self.view.constraints];

    NSDictionary *bindings = NSDictionaryOfVariableBindings(
        imageView, titleLabel, artistLabel, button);

    if (IS_IPAD ||
        UIDeviceOrientationIsPortrait(self.interfaceOrientation) ||
        (self.interfaceOrientation == UIDeviceOrientationUnknown))
    {
        for (UIView *view in @[imageView,
                               titleLabel, artistLabel, button])
        {
            CENTER_VIEW_H(self.view, view);
            CONSTRAIN_VIEWS(self.view, @"|V:-80-[imageView]-30-\\
                [titleLabel]-0)-[artistLabel]-15-[button]->=0)-|",
                bindings);
        }
    }
    else
    {
        // Center image view on left
        CENTER_VIEW_V(self.view, imageView);

        // Lay out remaining views
        CONSTRAIN(self.view, imageView, @"H:|-[imageView]*");
        CONSTRAIN(self.view, titleLabel, @"H:[titleLabel]-15-*");
        CONSTRAIN(self.view, artistLabel, @"H:[artistLabel]-15-*");
        CONSTRAIN(self.view, button, @"H:[button]-15-*");
        CONSTRAIN_VIEWS(self.view, @"V:|-(>0)-[titleLabel]->=0)\\
            -[artistLabel]-15-[button]");

        // Make sure titleLabel doesn't overlap
        CONSTRAIN_VIEWS(self.view,
            @"H:[imageView]->=0)-[titleLabel]*, bindings);
    }
}
// Catch rotation changes
```