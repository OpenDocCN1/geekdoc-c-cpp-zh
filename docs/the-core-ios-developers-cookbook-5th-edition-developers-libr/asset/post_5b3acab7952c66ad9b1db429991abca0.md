
![](img/7fb1770b24e24978c260ab0c4aeba5d4_263_0.png)

Figure 6-5 Otherwise identical, these two text fields produce different results upon becoming first responder. The top field (left image) presents a standard keyboard. The solid-color view assigned to the bottom field’s inputView property (right image) replaces the system keyboard.

Because the purple view offers no interactive elements, there’s not much you can do. You cannot enter text; you cannot dismiss the “keyboard.” You can only marvel at the functionality of displaying a custom view. Reselect the top text field to switch back to the standard keyboard.

For the most part, custom input views are not used for text input in real-life coding. Although input views play an important role in other design patterns, especially gaming, their utility for text is fairly limited. That’s because the inputAccessoryView property expands keyboard options without sacrificing built-in keys. Further, the range of keyboard options now includes numeric and decimal entry (added in iOS 4.1). These were the prevailing requirements for designing custom keyboards in early iOS releases.

Where do custom input views make sense when working with text? For those willing to spend time and effort developing their own keyboards, taking into account the various platforms and orientations, not to mention Shift modifier keys, input views provide complete control over the user experience. You create a fully customized skinny input element that replaces the system keyboard with a look and feel uniquely suited to your design. This requires a huge amount of work, at many levels.

Recipe 6-4 provides a barebones example of a custom text-input view. Instead of character entry, it offers two buttons: One types Hello, and the other types World (see Figure 6-6). When tapped, each button inserts the word into its attached text view.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_264_0.png)

Figure 6-6 The custom keyboard attached as this text view’s input view allows users to enter Hello and World—and that’s all.

The challenge in creating a custom text-input view like this lies in how the text changes propagate back to the first responder. iOS offers no direct link or property that tells a custom input view who its owner is, nor can you use simple superview properties. Because of this challenge, you might want to implement a simple class extension to UIView to recover the current first responder:

```objective-c
@interface UIView (FirstResponderUtility)
+ (UIView *)currentResponder;
@end

@implementation UIView (FirstResponderUtility)
- (UIView *)findFirstResponder
{
    if ((self isFirstResponder)) return self;

    for (UIView *view in self.subviews)
    {
        UIView *responder = [view findFirstResponder];
        if (responder) return responder;
    }
    return nil;
}

+ (UIView *)currentResponder
{
    UIWindow *keyWindow = [[UIApplication sharedApplication] keyWindow];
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

## Recipe 6-4 Creating a Custom Input View

```objective-c
@interface InputToolbar : UIToolbar
@end

@implementation InputToolbar
{
    UIView *responderView;
}

- (void)insertString:(NSString *)string
{
    if (!responderView || ![responderView isFirstResponder])
    {
        responderView = [UIView currentResponder];
        if (!responderView) return;
    }

    if ([responderView isKindOfClass:[UITextView class]])
    {
        UITextView *textView = (UITextView *)responderView;
        NSMutableString *text =
            [NSMutableString stringWithString:textView.text];
        NSRange range = textView.selectedRange;
        [text replaceCharactersInRange:range withString:string];
        textView.text = text;
        textView.selectedRange =
            NSMakeRange(range.location + string.length, 0);
    }
    else
        NSLog(@"Cannot insert %@ in unknown class type (%@)",
            string, [responderView class]);
}

// Perform the two insertions.
// (void)hello:(id)sender { [self insertString:@"Hello "]; }
// (void)world:(id)sender { [self insertString:@"World "]; }

// Initialize the bar buttons on the toolbar
// (instancetype)initWithFrame:(CGRect)aFrame
{
    self = [super initWithFrame:aFrame];
    if (self)
    {
        NSMutableArray *theItems = [NSMutableArray array];
        [theItems addObject:SYSBARBUTTON(
            UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(
            @"Hello", @selector(hello:))];
        [theItems addObject:SYSBARBUTTON(
            UIBarButtonSystemItemFlexibleSpace, nil)];
        [theItems addObject:BARBUTTON(
            @"World", @selector(world:))];
        [theItems addObject:SYSBARBUTTON(
            UIBarButtonSystemItemFlexibleSpace, nil)];
        self.items = theItems;
    }
    return self;
}
@end
```

## Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 6.

## Recipe: Making Text-Input-Aware Views

While only a few views support text input by default, with a bit of effort, you can add keyboard support to almost any view. The key is the simple UIKeyInput protocol. By combining it with a little first responder manipulation, you can update any view to accept text input.

Recipe 6-5 illustrates how to transform a standard UIToolbar into a view that accepts keyboard entry, letting users type text directly into the toolbar, as shown in Figure 6-7. As the user types, the toolbar text updates, even properly handling the Delete key.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_267_0.png)

Figure 6-7 Adding the UIKeyInput protocol to a toolbar transforms the view into one that can accept and display keyboard input, including deletions.

This recipe requires several features. First, the toolbar must declare the UIKeyInput protocol. This protocol announces that the view implements simple text entry and can display the system keyboard (or a custom keyboard, if desired) when it becomes first responder.

Second, the toolbar must retain state—that is, the string being entered must be stored. Saving the string as a retained mutable property allows the toolbar to know what text it is currently working with and to display that text to the user.

Next, the toolbar must be able to become first responder. It does so in two ways: by implementing canBecomeFirstResponder (returning YES) and by catching touches to detect when it should assume that role. Adding a touch handler allows the toolbar to become the first responder when a user touches the view.

Finally, it must implement the three required UIKeyInput protocol methods: hasText, insertText:, and deleteBackward. These methods do exactly what their names imply. The hasText method returns YES whenever the view has any text available. The other two methods insert text at the current insertion point (always at the end for this recipe) and delete one character at a time from the end of the displayed text.

By declaring the protocol, becoming first responder, and handling both the string state and the input callbacks, Recipe 6-5 provides a robust way to add basic text entry to standard UIView elements. You can extend these same text features to many other classes, including labels, navigation bars, buttons, and so forth, to use in your applications as needed.

## Recipe 6-5 Adding Keyboard Input to Nontext Views

```objective-c
@interface KeyInputToolbar: UIToolbar <UIKeyInput>
@end

@implementation KeyInputToolbar
{
    NSMutableString *string;
}

// Is there text available that can be deleted
- (BOOL)hasText
{
    if (!string || !string.length) return NO;
    return YES;
}

// Reload the toolbar with the string
- (void)update
{
    NSMutableArray *theItems = [NSMutableArray array];
    [theItems addObject:SYSBARBUTTON(UIBarButtonSystemItemFlexibleSpace, nil)];
    [theItems addObject:BARBUTTON(string, @selector(becomeFirstResponder))];
    [theItems addObject:SYSBARBUTTON(UIBarButtonSystemItemFlexibleSpace, nil)];
```
