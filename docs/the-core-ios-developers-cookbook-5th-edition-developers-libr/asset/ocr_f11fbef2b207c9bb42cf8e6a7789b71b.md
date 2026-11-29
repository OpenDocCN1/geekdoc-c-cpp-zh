Recipe 4-11 replicates the functionality of Recipe 4-10, this time using key frame animations. No helper class is required, and the code is significantly easier to write, understand, and manage.

# Recipe 4-11 Key Frame Animation

```
- (void)bounce
{
    // Prepare for animation
    self.navigationItem.rightBarButtonItem.enabled = NO;
    bounceView.transform = CGAffineTransformMakeScale(0.0001f, 0.0001f);
    bounceView.center = RECTCENTER(self.view.bounds);

    // Begin the key frame animation
    [UIView animateKeyframesWithDuration:0.6
        delay:0.0
        options:UIViewKeyframeAnimationOptionCalculationModeCubic
        animations:^{
        // Implied first key frame – current view (tiny)
        // Second key frame – make view big
        [(UIView addKeyframeWithRelativeStartTime:0.0
        relativeDuration:0.5
        animations:^{
        bounceView.transform =
        CGAffineTransformMakeScale(1.15f, 1.15f);
        }];

        // Third key frame – shrink to normal
        [(UIView addKeyframeWithRelativeStartTime:0.5
        relativeDuration:0.5
        animations:^{
        bounceView.transform =
        CGAffineTransformIdentity;
        }];
        completion:^(BOOL finished) {
        [self enable:YES];
        }];
    }
}
```

# Get This Recipe's Code

To find this recipe’s full sample project, point your browser to https://github.com/erica/OS-7-Cookbook and go to the folder for Chapter 4.