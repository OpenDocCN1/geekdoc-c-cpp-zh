No matter how simple your class, make sure your control vocabulary is as complete as possible. You cannot anticipate exactly how the class will be used in the future. Overdesigning your events provides flexibility for future use. Recipe 2-5 dispatches a wide range of events for what is, after all, a very simple control.

Where you dispatch events depends a lot on the control you end up building. Switch controls, for example, are really only interested in touch up events, which is when their value changes. Sliding controls, in contrast, center on touch movement and require continuing updates as the control tracks finger movement. Adjust your coding accordingly and be mindful of presenting appropriate visual changes during all parts of your touch cycle.

# Recipe 2-5 Building a Custom Color Control

```
@implementation ColorControl
- (instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self)
    {
        self.backgroundColor = [UIColor grayColor];
    }
    return self;
}

- (void)updateColorFromTouch:(UITouch *)touch
{
    // Calculate hue and saturation
    CGPoint touchPoint = [touch locationInView:self];
    float hue = touchPoint.x / self.frame.size.width;
    float saturation = touchPoint.y / self.frame.size.height;

    // Update the color value and change background color
    self.value = [UIColor colorWithHue:hue
                         saturation:saturation brightness:1.0 of alpha:1.0f];
    self.backgroundColor = self.value;
    [self sendActionsForControlEvents:UIControlEventValueChanged];
}

// Continue tracking touch in control
- (BOOL)continueTrackingWithTouch:(UITouch *)touch
          withEvent:(UIEvent *)event
{
    // Test if drag is currently inside or outside
    CGPoint touchPoint = [touch locationInView:self];
    if ([CGRectContainsPoint:self.frame, touchPoint])
    {
        // Update color value
```