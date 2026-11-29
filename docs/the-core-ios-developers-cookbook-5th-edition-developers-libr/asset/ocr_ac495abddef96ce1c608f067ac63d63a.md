```
[self sendActionsForControlEvents:
    UIControlEventTouchDragOutside];

// Adjust art based on the degree of drag
CGPoint dy = MAX(touchPoint.y - touchDownPoint.y, 0.0f);
dy = MIN(dy, self.bounds.size.height - 75.0f);
pullingView.frame = CGRectMake(10.0f,
    dy + 75.0f - ribbonImage.size.height,
    ribbonImage.size.width, ribbonImage.size.height);

// Detect if travel has been sufficient to trigger everything
if (dy > 75.0f) {
    // It has. Play a click, trigger the callback, and roll
    // the view back up.
    [self playClick];
    [UIView animateWithDuration:0.3f animations:^{ 
        pullingView.frame = CGRectMake(10.0f,
            75.0f - ribbonImage.size.height,
            ribbonImage.size.width,
            ribbonImage.size.height);
    } completion:^(BOOL finished) {
        [self sendActionsForControlEvents:
            UIControlEventValueChanged];
    }];
    // No more interaction needed or allowed
    return NO;
}

// Continue interaction
return YES;
}

- (void)endTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Test if touch ended inside or outside
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint([self bounds, touchPoint])
        [self sendActionsForControlEvents:
            UIControlEventTouchUpInside];
    else
        [self sendActionsForControlEvents:
            UIControlEventTouchUpOutside];
    // Roll back the ribbon, regardless of where the touch ended
```