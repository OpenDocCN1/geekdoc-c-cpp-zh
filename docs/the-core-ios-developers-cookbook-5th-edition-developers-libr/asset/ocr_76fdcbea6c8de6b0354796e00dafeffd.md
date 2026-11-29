```
@interface LimitedTextField : UITextField
@end
@implementation LimitedTextField
- (BOOL)canPerformAction:(SEL)action withSender:(id)sender
{
    UITextFieldRange *range = self.selectedTextRange;
    BOOL hasText = self.text.length > 0;

    if (action == @selector(cut:)) return [range empty];
    if (action == @selector(copy:)) return !range.empty;
    if (action == @selector(select:)) return hasText;
    if (action == @selector(selectAll:)) return hasText;
    if (action == @selector(paste:)) return NO;

    return NO;
}
@end
```

The lesson is this: Never underestimate the user's ability to thwart your design when you leave openings to do so.

# Recipe 6-9 Filtering User Text Entry

```
#define ALPHA @"ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz "

// IMPLEMENTATION TestBedViewController
- (BOOL)textField:(UITextField *)aTextField
shouldChangeCharactersInRange:(NSRange)range
replacementString:(NSString *)string
{
    NSMutableCharacterSet *cs =
    [NSMutableCharacterSet
    characterSetWithCharactersInString:@"*"];

    switch (segmentedControl.selectedSegmentIndex)
    {
        case 0:
        [cs addCharactersInString:ALPHA];
        break;
        case 1:
        [cs formUnionWithCharacterSet:
        [NSCharacterSet decimalDigitCharacterSet]];
        break;
        case 2:
        [cs formUnionWithCharacterSet:
        [NSCharacterSet decimalDigitCharacterSet]];
    }
```