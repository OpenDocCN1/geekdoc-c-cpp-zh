```
toItem:self.superview attribute:NSLayoutAttributeCenterY
multiplier:1.0f constant:0.0f];
}
@end
```

# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 5.

# Recipe: Setting Aspect Ratio

Constraint multipliers, the m of the y = m * x + b equation, can help set aspect ratios for your views. Recipe 5-4 demonstrates how to do this by relating a view's height (y) to its width (x) and setting the m value to the aspect. Recipe 5-4 builds an NSLayoutRelationEqual relationship between the width and height of a view, using the aspect ratio as the multiplier.

The recipe applies its aspect updates by managing a fixed constraint, which it stores locally in an NSLayoutConstraint variable called aspectConstraint. Each time the user toggles the aspect from 16:9 to 4:3 or back, this recipe removes the previous constraint and creates and then stores another one. It builds this new constraint by setting the appropriate multiplier and then adds it to the view.

To allow the view's sides some flexibility, while keeping the view reasonably large, the createLabel method in this recipe does two things. First, it uses width and height predicates. These request that each side exceed 300 points in length. Second, it prioritizes its requests. These priorities are high (750) but not required (1000), so the constraint system retains the power to adjust them as needed. The outcome is a system that can change aspects in real time and dynamically change its layout definition at runtime.

For readability, the aspect ratio constraint creation is embedded in the code in Recipe 5-4, but it can easily be added to the ConstraintHelper category.

Aspect ratio constraints can also be used for great effect with images to maintain the natural image aspect ratio. A view's content mode may not sufficiently preserve its natural image aspect. Utilize the size property provided by UIImage to build a natural aspect ratio constraint by dividing its width by its height.

# Recipe 5-4 Creating Aspect Ratio Constraints

```
- (UIView *)createLabelWithTitle:(NSString *)title cnParent:(UIView *)parentView
{
    UILabel *label = [[UILabel alloc] init];
    label.textAlignment = NSTextAlignmentCenter;
    label.text = title;
```