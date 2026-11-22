```
//8. Add the Text field
self.textfield = [[UITextField alloc]initWithFrame:
CGRectMake(0, 100, 100, 30)];
self.textfield.borderStyle =
UITextBorderStyleRoundedRect;
self.textfield.
translatesAutoresizingMaskIntoConstraints = NO;
[self.view addSubview:self.textfield];

//9. The Text field Constraints
NSLayoutConstraint *textFieldTopConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeTop
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:superview
attribute:NSLayoutAttributeTop multiplier:1.0
constant:60.0f];
NSLayoutConstraint *textFieldBottomConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeTop
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:self.rightButton
attribute:NSLayoutAttributeTop multiplier:0.8
constant:-60.0f];
NSLayoutConstraint *textFieldLeftConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeLeft
relatedBy:NSLayoutRelationEqual toItem:superview
attribute:
NSLayoutAttributeLeft multiplier:1.0
constant:30.0f];
NSLayoutConstraint *textFieldRightConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeRight
relatedBy:NSLayoutRelationEqual toItem:superview
attribute:
NSLayoutAttributeRight multiplier:1.0
constant:-30.0f];
```