# Recipe 1-7 Touch-Based Painting in a UIView

```
@implementation TouchTrackerView
{
UIBezierPath * path;
}
-(instancetype)initWithFrame:(CGRect)frame
{
    self = [super initWithFrame:frame];
    if (self) {
        self.multipleTouchEnabled = NO;
    }
    return self;
}
```

```
-(void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Initialize a new path for the user gesture
    path = [UIBezierPath bezierPath];
    path.lineWidth = 15.0; // 10.0 : 4.0f;
    UITouch *touch = [touches anyObject];
    [path moveToPoint:[touch locationInView:self]];
}
```

```
-(void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event
{
    // Add new points to the path
    UITouch *touch = [touches anyObject];
    [self.path addLineToPoint:[touch locationInView:self]];
    [self setNeedsDisplay];
}
```

```
-(void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    UITouch *touch = [touches anyObject];
    [path addLineToPoint:[touch locationInView:self]];
    [self setNeedsDisplay];
}
```

```
-(void)touchesCancelled:(NSSet *)touches
withEvent:(UIEvent *)event
{
    [self touchesEnded:touches withEvent:event];
}
```

```
-(void)drawRect:(CGRect)rect
/
```