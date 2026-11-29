```
{
    UIView *responder = [view findFirstResponder];
    if (responder) return responder;
}
    return nil;
}

+ (UIView *)currentResponder
{
    UIWindow *keyWindow =
    [[UIApplication sharedApplication] keyWindow];    ,
    return [keyWindow findFirstResponder];
}
@end
```

> **Note**
> 
> In the preceding code snippet, the class method, currentResponder, is named to marginally avoid conflict with private APIs.
> 
> firstResponder is an actual unpublished method. When adding category methods to Apple's classes in production code (rather than sample code, which this is), a good rule of thumb is to prefix all method names with your initials, your company's initials, or some other unique identifier. This ensures that your method names do not overlap with Apple's or (importantly) with any methods Apple might add in the future. To enhance readability and recognition of method names in samples, this book does not follow this advice.

Recipe 6-4 builds a custom UIToolbar as an input view that displays two options (Hello and World). When tapped, the toolbar inserts a string into the first responder’s text. It retrieves the first responder if this has not yet been set. Then it checks that the responder is a kind of UITextView. Only then does it insert the new text.

Certain truths are universally acknowledged regarding input views. First, the owner of a presented input view is always first responder. Second, that owner is a subview of the application’s key window. You can leverage these facts in code, although you’ll probably want to expand the minimal error condition checking shown in Recipe 6-4, particularly with regard to the reuse of the responderView instance variable.

# Recipe 6-4 Creating a Custom Input View

```
@interface InputToolbar : UIToolbar
@end

@implementation InputToolbar
{
    UIView *responderView;
}
```