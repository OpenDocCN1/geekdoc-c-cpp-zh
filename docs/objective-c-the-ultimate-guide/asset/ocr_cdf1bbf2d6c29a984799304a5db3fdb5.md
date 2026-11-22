```
constraintWithItem:self.leftButton attribute:NSLayoutAttributeCenterY
relatedBy:NSLayoutRelationEqual toItem:superview
attribute: NSLayoutAttributeCenterY multiplier:1.0f
constant:0.0f];
/* 4. Add constraints to the button's supervisor*/
[superview addConstraints:@[ leftButtonXConstraint,
leftButtonYConstraint]];
/* 5. Create the rightButton and add to our view*/
self.rightButton = [UIButton buttonWithType:UIButtonTypeRoundedRect];
self.rightButton.
translatesAutoresizingMaskIntoConstraints = NO;
[self.rightButton setTitle:@"RightButton" forState:UIControlStateNormal];
[self.view addSubview:self.rightButton];
/* 6. Constraint to the position RightButton's X*/
NSLayoutConstraint *rightButtonXConstraint =
[NSLayoutConstraint
constraintWithItem:self.rightButton attribute:NSLayoutAttributeCenterX
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:superview attribute:
NSLayoutAttributeCenterX multiplier:1.0
constant:60.0f];
/* 7. Constraint to the position RightButton's Y*/
rightButtonXConstraint.priority =
UILayoutPriorityDefaultHigh
NSLayoutConstraint *centerYMyConstraint =
[NSLayoutConstraint
constraintWithItem:self.rightButton attribute:NSLayoutAttributeCenterY
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:superview attribute:
NSLayoutAttributeCenterY multiplier:1.0f
constant:0.0f];
[superview addConstraints:@[centerYMyConstraint,
rightButtonXConstraint]];
```