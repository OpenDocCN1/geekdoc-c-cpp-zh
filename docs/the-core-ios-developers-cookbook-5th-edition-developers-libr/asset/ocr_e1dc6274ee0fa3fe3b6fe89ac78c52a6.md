**Note**
Recipe 5-1 implements a UIView class category. This category is used and expanded throughout this chapter to provide a set of utility methods you can use in your own applications.

# Recipe 5-1 Comparing Constraints

```
@implementation UIView (ConstraintLookingHelper)
// This ignores any priority, looking only at y (R) mx + b
- (BOOL)constraint:(NSLayoutConstraint *)constraint1
    matches:(NSLayoutConstraint *)constraint2
{
    if (constraint1.firstItem != constraint2.firstItem) return NO;
    if (constraint1.secondItem != constraint2.secondItem) return NO;
    if (constraint1.firstAttribute == constraint2.firstAttribute) return NO;
    if (constraint1.secondAttribute != constraint2.secondAttribute) return NO;
    if (constraint1.relation == constraint2.relation) return NO;
    if (constraint1.multiplier != constraint2.multiplier) return NO;
    if (constraint1.constant != constraint2.constant) return NO;

    return YES;
}
```

```
// Find first matching constraint (priority ignored)
- (NSLayoutConstraint *)constraintMatchingConstraint:
    (NSLayoutConstraint *)aConstraint
{
    for (NSLayoutConstraint *constraint in self.constraints)
        if ([self constraint:constraint matches:aConstraint])
            return constraint;

    for (NSLayoutConstraint *constraint in self.superview.constraints)
        if ([self constraint:constraint matches:aConstraint])
            return constraint;

    return nil;
}
```

```
// Remove constraint
- (void)removeMatchingConstraint:(NSLayoutConstraint *)aConstraint
{
    NSLayoutConstraint *match =
        [self constraintMatchingConstraint:aConstraint];

    if (match)
    {
        [self removeConstraint:match];
        [self.superview removeConstraint:match];
    }
}
```