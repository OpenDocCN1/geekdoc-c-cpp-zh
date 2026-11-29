```
// Use a time delay to simulate a task finishing
[self performSelector:@selector(removeOverlay:)
withObject:overlayView afterDelay:5.0];
}
```

# Get This Recipe's Code

To find this recipe’s full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 3.

# Tappable Overlays

A custom overlay can present information as well as limit interaction. You can easily expand the overlay approach from Recipe 3-3 so that the view dismisses itself on a touch. When tapped, the view removes itself from the screen. This behavior makes the view particularly suitable for showing information in a way normally reserved for the UIAlertView class:

```
@interface TappableOverlay : UIView

@end

@implementation TappableOverlay
- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Remove this view when it is touched
    [self removeFromSuperview];
}

@end
```

# Recipe: Custom Modal Alert View

The simplicity and lack of flexibility of the UIAlertView is often too limiting. While Recipe 3-3 provides a simple modal overlay that is perfect for providing progress during long-running tasks, sometimes you want a fully capable and configurable alert view that doesn’t have the artificial restrictions that Apple places on UIAlertView.

Recipe 3-4 provides an alert view that is nearly fully customizable. You can add subviews and configure any element of the UI to meet your needs, including borders, backgrounds, and subview placement. Bypassing the built-in alert allows for custom transition animations. Recipe 3-4 provides a bounce effect during presentation and dismissal. The bounce is implemented with an affine scale transformation, which is covered in more detail in Chapter 5, “View Constraints.”