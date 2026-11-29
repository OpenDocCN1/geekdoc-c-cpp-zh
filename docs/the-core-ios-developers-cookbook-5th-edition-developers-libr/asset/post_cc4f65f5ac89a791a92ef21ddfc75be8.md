
- centerX and centerY—The x-axis and y-axis centers of the view's alignment rectangle.
- baseline—The alignment rectangle's baseline, typically a fixed offset above its bottom attribute.

The relation verbs compare values. Constraint math is limited to three relations: setting equality or setting lower and upper bounds for comparison. You can use the following layout relations:

- Less-than inequality—NSLayoutRelationLessThanOrEqual
- Equality—NSLayoutRelationEqual
- Greater-than inequality—NSLayoutRelationGreaterThanOrEqual

You might not think that these three relations would give you much to work with. However, these three relations cover all the ground needed for user interface layout. They offer ways to set specific values and apply maximum and minimum limits.

## Constraint Math

All constraints, regardless of how they are created, are essentially equations or inequalities in the following form:

```
y (relation) m * x + b
```

If you have a math background, you may have seen a form more like this, with R referring to the relationship between y and the computed value on the right side:

```
y R m * x + b
```

y and x are view attributes of the kind you just read about above, such as width or centerY or top. Here, m is a constant scaling factor, and b is a constant offset. For example, you might say, “View B’s left side should be placed 15 points to the right of View A’s right side.” The relation equation that results is something like this:

```
View B's left = View A's right + 15
```

Here, the relation is equality, the constant offset (b) is 15, and the scaling factor, or multiplier (m), is 1. We’ve taken care here to keep the equation above from looking like code because, as you’ll see, you do not use code directly to declare your constraints in Objective-C.

Constraints do not have to use strict equalities. They can use inequality relations as well. For example, you might say, “View B’s left side should be placed at least 15 points to the right of View A’s right side,” or

```
View B's left >= View A's right + 15
```

Offsets let you place fixed gaps between items, and multipliers let you scale. Scaling is especially useful when laying out grid patterns, letting you multiply by the height of a view rather than just add a fixed distance to the next view.

## The Laws of Constraints

Although you can think of constraints as hard “math,” they’re actually just preferences. iOS finds a layout solution that best matches your constraints; this solution may not always be unique. Here are a few basic facts about constraints:

- Constraints are relationships, not directional. You don’t have to solve the right side to calculate the left side.
- Constraints have priorities. Priorities range numerically from 0 to 1,000. The Auto Layout system uses priorities to sort constraints. Higher priorities are always satisfied before lower priorities. A priority of 99 is always considered after a priority of 100. During layout, the system iterates through any constraints you have added, attempting to satisfy them all. Priorities come into play when deciding which constraint has less sway. The 99 priority constraint will be broken in favor of the 100 priority constraint if the two come into conflict.

The highest priority you can assign is “required” (that is, UILayoutPriorityRequired) (value 1,000), which is also the default. A required priority should be satisfied exactly—for example, “This button is exactly this size.” So, when you assign a different priority, you’re actually attenuating that constraint’s sway within the overall layout system.

Even required priorities may be overridden when constraints come into conflict. Don’t be shocked if your 100x100 view ends up being presented at 102x107 if your constraints aren’t perfectly balanced. Table 5-1 details several priority presets and their values.

| Type | Value |
|---|---|
| UILayoutPriorityRequired (default) | 1,000 |
| UILayoutPriorityDefaultHigh | 750 |
| UILayoutPriorityDefaultLow | 250 |
| UILayoutPriorityFittingSizeLevel | 50 |

- Constraints don’t have any natural “order” outside priorities. All constraints of the same priority are considered at the same time. If you need some constraint to take precedence, assign it a higher priority than the others.
- Constraints can be approximated. Optional constraints try to optimize their results. Consider the constraint “View 2’s top edge should be at the same position as View 1’s bottom edge.” The constraint system attempts to squeeze these two views together by minimizing their distance. If other constraints prevent them from touching, the system places them as close as it can, minimizing the absolute distance between the two attributes.
- Constraints can have cycles. As long as all items are satisfied, it doesn’t matter which elements refer to which. Don’t sweat the cross-references. In this declarative system, circular references are okay, and you will not encounter infinite looping issues.
- Constraints are animatable. You can use `UIView` animation to gradually change from one set of constraints to another. In the animation block, call `layoutIfNeeded` after changing your constraints, and the views will animate from the previous constrained layout to the new layout.
- Constraints can refer to view siblings. You can align the center point of one view’s subview with the center point of an entirely different view as long as both views have a common view ancestor. For example, you might create a complex text entry view and align its rightmost button’s right attribute with the right attribute of an embedded image view below it. There’s just one limitation here, which follows next.
- Constraints should not cross bounds systems. Don’t cross into and out of scroll views, collection views, and table views for alignment. If there’s some sort of content view with its own bounds system, you avoid hopping out of that to an entirely different bounds system in another view. Doing so may not crash your app, but it’s not a good idea, and it’s not well supported by Auto Layout.
- Auto Layout may not play nicely with transforms. Exercise care when mixing transforms with Auto Layout, especially those that include rotation.
- Auto Layout does not work with iOS 7 UIKit Dynamics. You can use Auto Layout inside any view that’s affected by dynamic behaviors, but you cannot combine Auto Layout view placement with dynamic animator management.
- Auto Layout works with iOS 7 motion effects. The visual changes applied by `UIMotionEffect` instances won’t disturb your underlying layout as they only affect the view’s layer.
- Constraints can fail at runtime. If your constraints cannot be resolved (see the examples at the end of this chapter) and come into conflict, the runtime system chooses which constraints to disregard so it can present whatever view layout it can. This is usually ugly and nearly always not the visual presentation you intended. Auto Layout sends exhaustive descriptions of what went wrong to your Xcode console. Use these reports to fix your constraints and bring them into harmony with each other.
- Badly formed constraints will interrupt application execution. Unlike constraint conflicts, which produce error messages but allow your application to continue running, some constraint calls will actually crash your application through unhandled exceptions. For example, if you pass a constraint format string such as `@"V:[view1]-|"` (which is missing a colon after the letter V) to a constraint creation method, you’ll encounter a runtime exception:

> Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: 'Unable to parse constraint format'.

This error cannot be detected during compilation; you must carefully check your format strings by hand. Designing constraints in IB helps avoid bad-typo scenarios.
