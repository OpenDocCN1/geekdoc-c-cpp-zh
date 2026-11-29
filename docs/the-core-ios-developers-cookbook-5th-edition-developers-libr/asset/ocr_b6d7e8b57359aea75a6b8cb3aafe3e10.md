```
{
NSMutableArray *array = [NSMutableArray array];

// Fix the width
[array addObjectsFromArray: [NSArray arrayWithObjects:
constraintsWithVisualFormat:@"H:|[self(theWidth:750)]"
options:0 metrics:@{@"theWidth":@(self.size.width)}
views:NSDictionaryOfVariableBindings(self)]];

// Fix the height
[array addObjectsFromArray: [NSArray arrayWithObject:
constraintsWithVisualFormat:@"V:|[self(theHeight:750)]"
options:0 metrics:@{@"theHeight":@(self.size.height)}
views:NSDictionaryOfVariableBindings(self)]];

[self addConstraints:array];
}
```

```
-(void)constrainPosition:(CGPoint)aPoint
{
if (!self.superview) return;

NSMutableArray *array = [NSMutableArray array];

// X position
[array addObject: [NSLayoutConstraint constraintWithItem:self
attribute:NSLayoutAttributeLeft relatedBy:NSLayoutRelationEqual
toItem:self.superview attribute:NSLayoutAttributeLeft
multiplier:1.0f constant:aPoint.x]];

// Y position
[array addObject: [NSLayoutConstraint constraintWithItem:self
attribute:NSLayoutAttributeTop relatedBy:NSLayoutRelationEqual
toItem:self.superview attribute:NSLayoutAttributeTop
multiplier:1.0f constant:aPoint.y]]];

[self.superview addConstraints:array];
}
@end
```

# Get This Recipe's Code

To find this recipe’s full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 5.