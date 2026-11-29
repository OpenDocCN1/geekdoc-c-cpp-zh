
Upon reaching the trigger point, the continue tracking method returns NO, indicating that tracking has finished, and the control has finished its business for this particular interaction. If the touch trail fails to exceed the threshold or the user stops interacting without reaching that point, the control scrolls back its artwork to the beginning point. This resets the visual presentation, making it ready for the next interaction.

## Recipe 2-8 Building a Draggable Ribbon Control

```objective-c
- (BOOL)beginTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Establish touch down event
    CGPoint touchPoint = [touch locationInView:self];
    CGPoint ribbonPoint = [touch locationInView:pullImageView];

    // Find the data offset in the image
    Byte *bytes = (Byte *)ribbonData.bytes;
    uint offset = alphaOffset(ribbonPoint.x, ribbonPoint.y,
                              pullImageView.bounds.size.width);

    // Test for containment and alpha value to disallow touches
    // outside the ribbon and inside the notched area
    if (CGRectContainsPoint(pullImageView.frame, touchPoint) &&
        (bytes[offset] > 85))
    {
        [self sendActionsForControlEvents:UIControlEventTouchDown];
        touchDownPoint = touchPoint;
        return YES;
    }

    return NO;
}

- (BOOL)continueTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Once the user has interacted, don't wiggle any more
    wiggleCount = CGFLOAT_MAX;

    // Test for inside/outside touches
    CGPoint touchPoint = [touch locationInView:self];
    if (CGRectContainsPoint(self.frame, touchPoint))
    {
        [self sendActionsForControlEvents:
         UIControlEventTouchDragInside];
    }
    else
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchDragOutside];
    }

    // Adjust art based on the degree of drag
    CGFloat dy = MAX(touchPoint.y - touchDownPoint.y, 0.0f);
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
    if (CGRectContainsPoint(self.bounds, touchPoint))
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpInside];
    }
    else
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpOutside];
    }
    // Roll back the ribbon, regardless of where the touch ended
    [UIView animateWithDuration:0.3f animations:^{
        pullImageView.frame = CGRectMake(10.0f,
            75.0f - ribbonImage.size.height,
            ribbonImage.size.width, ribbonImage.size.height);
    }];
}

// Handle cancelled tracking
- (void)cancelTrackingWithEvent:(UIEvent *)event
{
    [self sendActionsForControlEvents:UIControlEventTouchCancel];
}
```

## Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 2.

## Recipe: Building a Custom Lock Control

We created the lock control you see in Figure 2-8 for a conference after wrapping up the last edition of this Cookbook. At that time, numerous people asked for this recipe to be included in the next edition. It’s surprisingly easy to build from a `UIControl` point of view. It consists of four elements: a backdrop, the lock image (which switches to an unlocked version on success), the drag track, and the thumb.

Recipe 2-9 shows the code that creates this control’s behavior. In this recipe, interactions have a generous margin. Touches within 20 points of the track and its thumb are considered proper hits. This control is quite Spartan, and the extra space (roughly half the size of a standard fingertip) allows more confident access to the control.

Similarly, users only need to drag over about 75% of the way to complete the action. Again, this margin confirms that the user has intended a full unlock, but it doesn’t require frustrating precision. It took a bit of fiddling and user testing to get the “springiness” right: after releasing the thumb, it’s pulled back to the left if you haven’t finished a successful drag. We ended up using a half second, slightly longer than most interface changes usually take. To compare, a keyboard usually appears in one-third of a second.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_116_0.png)

Figure 2-8 This simple lock control unlocks and removes itself after the user successfully swipes across at least three-quarters of the way.

## Recipe 2-9 Creating a Lock Control

```objective-c
- (BOOL)beginTrackingWithTouch:(UITouch *)touch
            withEvent:(UIEvent *)event
{
    // Test touches for start conditions
    CGPoint touchPoint = [touch locationInView:self];
    CGRect largeTrack =

    CGRectInset(trackView.frame, -20.0f, -20.0f);
    if (!CGRectContainsPoint(largeTrack, touchPoint))
        return NO;

    touchPoint = [touch locationInView:trackView];
    CGSize largeThumb =

    CGRectInset(thumbView.frame, -20.0f, -20.0f);
    if (!CGRectContainsPoint(largeThumb, touchPoint))
        return NO;

    // Begin tracking
    [self sendActionsForControlEvents:UIControlEventTouchDown];
    return YES;
}

- (BOOL)continueTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Stayed too far out?
    CGPoint touchPoint = [touch locationInView:self];
    CGRect largeTrack =
    CGRectInset(trackView.frame, -20.0f, -20.0f);
    if (!CGRectContainsPoint(largeTrack, touchPoint))
    {
        // Reset on failed attempt
        [UIView animateWithDuration:0.2f animations:^{
            NSLayoutConstraint *constraint = [trackView constraintNamed:THUMB_POSITION_TAG];
            constraint.constant = 0;
            [trackView layoutIfNeeded];
        }];
        return NO;
    }

    // Track the user movement by updating the thumb
    touchPoint = [touch locationInView:trackView];
    [UIView animateWithDuration:0.0f animations:^{
        NSLayoutConstraint *constraint = [trackView constraintNamed:THUMB_POSITION_TAG];
        constraint.constant = touchPoint.x;
        [trackView layoutIfNeeded];
    }];
    return YES;
}

- (void)endTrackingWithTouch:(UITouch *)touch
    withEvent:(UIEvent *)event
{
    // Test if touch ended with unlock
    CGPoint touchPoint = [touch locationInView:trackView];
    if (touchPoint.x > trackView.frame.size.width * 0.75f)
    {
        // Complete by unlocking
        _value = 0;
        self.userInteractionEnabled = NO;
        [self sendActionsForControlEvents:
            UIControlEventValueChanged];

        // Fade away and remove
        [UIView animateWithDuration:0.5f animations:^{
            self.alpha = 0.0f;
        } completion:^(BOOL finished) {
            [self removeFromSuperview];
        }];
    }
    else
    {
        // Reset on failed attempt
        [UIView animateWithDuration:0.2f animations:^{
            NSLayoutConstraint *constraint = [trackView constraintNamed:THUMB_POSITION_TAG];
            constraint.constant = 0;
            [trackView layoutIfNeeded];
        }];
    }

    if (CGRectContainsPoint(trackView.bounds, touchPoint))
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpInside];
    }
    else
    {
        [self sendActionsForControlEvents:
            UIControlEventTouchUpOutside];
    }
}

- (void)cancelTrackingWithEvent:(UIEvent *)event
{
    [self sendActionsForControlEvents:
        UIControlEventTouchCancel];
}
```

## Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 2.
