```
```swift
// Add a content view for auto layout
contentView = [[UIView alloc] initWithFrame:self.bounds];
[self addSubview:contentView];
contentView.autoresizingMask =
UIViewAutoresizingFlexibleHeight |
UIViewAutoresizingFlexibleWidth;
```
```

```
```swift
// Add layer styling
self.layer.borderColor = [UIColor blackColor].CGColor;
self.layer.borderWidth = 2;
self.layer.cornerRadius = 20;
self.clipsToBounds = YES;
```
```

```
```swift
// Create label
_label = [[UILabel alloc] init];
[contentView addSubview:_label];
_label.translatesAutoresizingMaskIntoConstraints = NO;
_label.numberOfLines = 0;
_label.textAlignment = NSTextAlignmentCenter;
```
```

```
```swift
// Create button
_button = [UIButton buttonWithType:UIButtonTypeSystem];
[contentView addSubview:_button];
_button.translatesAutoresizingMaskIntoConstraints = NO;
```
```

```
```swift
// Layout subviews on content view
for (NSString *constraintString in
@[@"V:|-[_label]-["_", @"H:|-[button]-|"]
{
    NSArray *constraints = [NSLayoutConstraint
    constraintsWithVisualFormat:constraintString
    options:0 metrics:nil
    views:NSDictionaryOfVariableBindings(_button, _label)];
    [contentView addConstraints:constraints];
}
```
```

```
```swift
- (instancetype)initWithFrame:(CGRect)frame
{
    if ((self = [super initWithFrame:frame])) return self;
    [self internalCustomAlertInitializer];
    return self;
}
```
```

```
```swift
- (instancetype)initWithCoder:(NSCoder *)aDecoder
{
```
```